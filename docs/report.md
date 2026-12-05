# 3DSRNGTool 計算まわり調査レポート

対象: https://github.com/wwwwwwzx/3DSRNGTool  
確認リビジョン: `master` / commit `ae5d176`  
パスは `repo/3DSRNGTool/` 配下を基準とする。

## 0. 処理フローの可視化

### 0-1. 全体フローチャート

書き出し画像: [PNG](diagrams/overview.png) / [SVG](diagrams/overview.svg)

```mermaid
flowchart TD
    A["Search_Click<br/>MainForm.cs:1739"] --> B{"世代"}
    B -->|Gen6| C["Search6()<br/>MainForm_Core.cs:13"]
    B -->|Gen7| D["Search7()<br/>MainForm_Core.cs:202"]
    C --> C1["Normal / Timeline / Horde / Egg / ID"]
    D --> D1["Normal / AroundTarget / Timeline / TimelineLeap / Egg / ID"]
    C1 --> E["getsetting(rng)<br/>MainForm.cs:1230<br/>Framesクリア / filter / igenerator / RNGPool.CreateBuffer"]
    D1 --> E
    E --> F["ループ min..max<br/>MainForm_Core.cs"]
    F --> G["RNGPool.AddNext<br/>RNGPool.cs:78"]
    G --> H["RNGPool.Generate6/7/Egg7<br/>RNGPool.cs:97-122"]
    H --> I["IGenerator.Generate()<br/>各Stationary/Wild/Egg"]
    I --> J["EC/PID/PSV/Shiny/IV/Nature/Ability/Gender<br/>RNGResult.cs:8 / 生成器"]
    J --> K{"filter.CheckResult<br/>RNGFilters.cs:65"}
    K -->|不一致| F
    K -->|一致| L["Frames.Add(new Frame(...))"]
    L --> F
    F -->|検索終了| M["AdjustDGVColumns<br/>MainForm.cs:1692"]
    M --> N["DGV.DataSource = Frames<br/>MainForm.cs:1733"]
    N --> O["DGV_CellFormatting<br/>色・IV装飾<br/>MainForm.cs:1768"]
```

### 0-2. コンポーネント間のシーケンス

書き出し画像: [PNG](diagrams/sequence.png) / [SVG](diagrams/sequence.svg)

```mermaid
sequenceDiagram
    autonumber
    participant UI as MainForm
    participant Core as Search6/Search7
    participant Pool as RNGPool
    participant Gen as IGenerator
    participant Filter as RNGFilters
    participant DGV as DataGridView

    UI->>Core: Search_Click → Search6/7
    Core->>Core: getsetting()
    Core->>Pool: CreateBuffer(rng)
    loop Frame Range
        Core->>Pool: AddNext(rng)
        Core->>Pool: Generate6/7/Egg7
        Pool->>Gen: Generate()
        Gen-->>Pool: RNGResult(IV/Nature/PID/PSV)
        Pool-->>Core: RNGResult
        Core->>Filter: CheckResult(result)
        alt フィルター通過
            Core->>Core: Frames.Add(Frame)
        end
    end
    Core-->>UI: 検索完了
    UI->>DGV: AdjustDGVColumns / DataSource=Frames
    DGV->>DGV: CellFormatting(色・IV装飾)
```

### 0-3. 1フレーム分の判定内訳

書き出し画像: [PNG](diagrams/frame-judgement.png) / [SVG](diagrams/frame-judgement.svg)

```mermaid
flowchart LR
    EC["EC生成"] --> PID["PID生成"]
    PID --> PSV["PSV = ((PID>>16)^(PID&0xFFFF))>>4"]
    PSV --> Shiny{"PSV == TSV?"}
    Shiny -->|Yes| S["Shiny=true<br/>PRV==TRVならSquareShiny"]
    Shiny -->|No| NS["Shiny=false"]
    PID --> IV["IVs"]
    PID --> N["Nature"]
    PID --> AB["Ability / Gender"]
    S --> F["RNGFilters.CheckResult"]
    NS --> F
    IV --> F
    N --> F
    AB --> F
    F --> R["FrameとしてFramesへ"]
```

### 0-4. テキスト版（Mermaid非対応環境向け）

```text
Search_Click
  ├─ Gen6: Search6 ─┐
  └─ Gen7: Search7 ─┴─ getsetting()
                         ├─ Frames.Clear()
                         ├─ filter = FilterSettings
                         ├─ RNGPool.igenerator = getGenerator()
                         └─ RNGPool.CreateBuffer(rng)

  loop Frame Range (min..max)
    RNGPool.AddNext(rng)
      └─ RNGPool.Generate6/7/Egg7
           └─ IGenerator.Generate()
                └─ EC / PID / PSV / Shiny / IV / Nature / Ability / Gender
    filter.CheckResult(result)
      ├─ NG: 破棄（continue）
      └─ OK: Frames.Add(new Frame(result, frame))
  end

AdjustDGVColumns()
  └─ DGV.DataSource = Frames
       └─ DGV_CellFormatting（色違い行・IV装飾）
```

## 1. フレーム生成 → 個体値・性格・PSV判定 → 結果リスト表示の流れ

1. **検索開始（共通入口）**  
   `MainForm.cs:1739-1765` `Search_Click`  
   IV範囲チェック後、Gen6なら `Search6()`、Gen7なら `Search7()` を呼び、その後 `AdjustDGVColumns()` で結果をDGVへバインドする（`MainForm.cs:1757-1761`）。

2. **世代・手法ごとのディスパッチ**  
   - Gen6: `MainForm_Core.cs:13-29` `Search6()` → Normal / Timeline / Horde / Egg / ID  
   - Gen7: `MainForm_Core.cs:202-231` `Search7()` → ID / Egg / Timeline / AroundTarget / Normal  
   例: Gen6通常は `MainForm_Core.cs:31-55`、Gen7通常は `MainForm_Core.cs:233-290`、Gen7タイムラインは `MainForm_Core.cs:395-449`。

3. **検索前準備（フィルター・生成器・RNGバッファ）**  
   `MainForm.cs:1230-1296` `getsetting(IRNG rng)`  
   - `Frames` をクリア（`MainForm.cs:1233-1234`）
   - `filter = FilterSettings`、`RNGPool.igenerator = getGenerator(Method)`（`MainForm.cs:1236-1239`）
   - `RNGPool.CreateBuffer(rng, buffersize)`（`MainForm.cs:1295`）

   `RNGPool` 側: `Core/RNGPool.cs:58-76` `CreateBuffer`、`78-89` `AddNext`、`97-122` `Generate6/Generate7/GenerateEgg7`。

4. **フレームごとの生成・判定**  
   例（Gen6通常）: `MainForm_Core.cs:41-54`  
   `min` までRNGを進める → `getsetting()` → `min..max` で  
   `RNGPool.AddNext(rng)` → `RNGPool.Generate6()` → `filter.CheckResult(result)` → 通過なら `Frames.Add(new Frame(...))`。

   `RNGPool.Generate6/7` は `IGenerator.Generate()` を呼ぶ（`Core/IGenerator.cs:5-7`）。

   実際の個体値・性格・PID・PSV・色判定は各生成器:
   - `Gen6/Stationary6.cs:18-88`（EC→PID/PSV判定→IV→Ability→Nature→Gender）
   - `Gen7/Stationary7.cs:29-104`（同上）
   - `Gen6/Wild6.cs:114-226`、`Gen7/Wild7.cs:58-173`
   - `Gen6/Egg6.cs:18-105`、`Gen7/Egg7.cs:14-102`

   PSV/PRVそのものは `Core/RNGResult.cs:8-9`:
   `PSV = ((PID >> 16) ^ (PID & 0xFFFF)) >> 4`、`PRV = ... & 0xF`。  
   生成器内で `PSV == TSV` なら `Shiny = true`、`PRV == TRV` なら `SquareShiny = true`（例: `Stationary6.cs:39-59`、`Stationary7.cs:58-78`、`Egg7.cs:76-90`）。

   性格は生成器内（例: `Stationary6.cs:79`、`Stationary7.cs:98`、`Wild7.cs:158-159`）。隠れ特性/個体値チェックは `Core/RNGFilters.cs:26-57` と `65-108` `CheckResult`。隠れパワー値もここで計算される（`RNGFilters.cs:51-57`、`Pokemon/Pokemon.cs:129-132`）。

5. **結果リスト表示**  
   `MainForm.cs:1692-1737` `AdjustDGVColumns()`  
   最後に `DGV.DataSource = Frames;`（`MainForm.cs:1733`）、`DGV_CellFormatting` を登録（`1734`）。  
   表示色（色違い行の水色など）は `MainForm.cs:1768-1824` `DGV_CellFormatting` が `Frames[index].rt.Shiny` 等を見て設定する（特に `1776-1784`）。  
   DGVは手動列定義＋`VirtualMode` で、`MainForm.Designer.cs:620-698`（`VirtualMode = true` は `694`）。

## 2. 検索計算は単スレッドか、並列化されているか

**メインのフレーム検索は単スレッドである。**  
`Search6()` / `Search7()` と各 `Search*` はすべて通常の `for` ループで、`Task` / `Parallel` / `BackgroundWorker` は使っていない（`MainForm_Core.cs` 全体）。`Search_Click` から同期実行されるため、検索中はUIスレッドを占有する。

並列化されているのは**シード探索系の別機能だけ**:
- `Util/MTSeedFinder.cs:213-234`（`Parallel.For` は `223`）
- `Util/TinySeedFinder.cs:129-143`（`Parallel.For` は `134`）

注意点として `RNGPool` は静的共有状態（`Core/RNGPool.cs:5-17`, `94-95`）なので、メイン検索を単純に `Parallel.For` 化すると競合する。並列化するならスレッドごとに独立したRNGPool/生成器/結果リストを持つ必要がある。結果上限は `MainForm.cs:17` の `MAX_RESULTS_NUM = 100000`。

## 3. 検索範囲（Frame Range）のデフォルト値

デフォルトは**起動時に `B_ResetFrame_Click` が呼ばれて決まる**。

- `MainForm.cs:68-140` `MainForm_Load` 内、`MainForm.cs:135` で `B_ResetFrame_Click(null, null)`。
- `MainForm.cs:877-886` `B_ResetFrame_Click`:
  - `Frame_min.Value = FuncUtil.getstartingframe(Gameversion.SelectedIndex, MainRNGEgg.Checked ? 0 : Method);`（`879`）
  - `TargetFrame.Value = 5000;`（`880`）
  - `Frame_max.Value = 50000;`（`881`）
  - `TimeSpan.Value = 3600;`（`882`）
- `Util/FuncUtil.cs:215-222` `getstartingframe`:
  - Gen6または卵 → `0`
  - SM（Gen7通常）→ `418`、SMのID → `1012`
  - USUM（Gen7通常）→ `478`、USUMのID → `1132`

補足:
- Designer上の初期値は明示されておらず0、最大値は1e8（`MainForm.Designer.cs:3688-3710`）だが、ロード時に最大値が `FuncUtil.MAXFRAME`（10億、`FuncUtil.cs:110`）へ上書きされる（`MainForm.cs:79-80`）。
- 設定ファイルにはFrame Rangeは保存されていない（`Properties/Settings.settings` に該当項目なし）。
- Gen7では検索開始時に下限がさらにクランプされる（`MainForm_Core.cs:204`）。
- `AroundTarget` 選択時は `TargetFrame ± 100` が実範囲になる（Gen6: `MainForm_Core.cs:36-39`, `109-112`, `149-152`、Gen7: `MainForm_Core.cs:294-300`）。
- タイムライン系は `Frame_max` ではなく `TimeSpan` を使うため、同じ「Frame Range」でも経路によって意味が変わる（例: `MainForm_Core.cs:67`, `412`）。

## 4. 「連続色フレームのクラスタ化＋幅でフィルター/ソート」の最小変更箇所

**結論: 生成ループ（`Search6`/`Search7`）には触らず、全検索が合流する `MainForm.Search_Click` と、バインド直前の `AdjustDGVColumns` に入れるのが最小である。**

理由:
- すべてのGen6/Gen7検索結果は `Frames`（`List<Frame>`）に集約される（`MainForm.cs:56`）。
- 表示は `DGV.DataSource = Frames` の1箇所（`MainForm.cs:1733`）。
- 色判定も `DGV_CellFormatting` が `Frames[index].rt.Shiny` を見るだけ（`MainForm.cs:1771-1777`）。
- `Frames` を別リストに差し替えると `DGV_CellFormatting` の `Frames[index]` 参照（`1771-1773`）も直す必要があるため、**`Frames` 自体を並べ替え・注釈付けしてバインドする**のが変更が少ない。

具体的な最小変更セット:

1. **クラスタ計算の挿入点**  
   `MainForm.cs:1756-1761` の `Search6()/Search7()` の直後、`AdjustDGVColumns()` の直前。  
   ここで `if (Method != 4)` のようにID検索を除外し、`Frames` に対して
   「`rt.Shiny`（必要なら `SquareShiny`）の連続区間をクラスタ化 → `ClusterWidth` 付与 → 幅でフィルタ/ソート」
   を行う新メソッドを1回呼ぶ。  
   `AdjustDGVColumns` 内の `DGV.DataSource = Frames`（`MainForm.cs:1733`）より前なら、再バインドも不要。

2. **行に幅情報を持たせる**  
   `Controls/Frame.cs:28-72` に `ClusterId`, `ClusterWidth`, `IsClusterHead` などを追加。  
   既存の `Frame.FrameNum`（`Frame.cs:29`）と `rt.Shiny` を使ってクラスタを作れる。

3. **幅列の表示**  
   `MainForm.Designer.cs` の `DGV.Columns.AddRange`（`634-668` 付近）に `dgv_clusterwidth` を追加し、`DataPropertyName = "ClusterWidth"` に設定。  
   表示可否は `AdjustDGVColumns` の列Visible設定群（`MainForm.cs:1705-1732`）に1行追加。

4. **幅フィルター/ソートUI**  
   `Filters` グループ（`MainForm.Designer.cs:4027-4052` 付近）か `RNGInfo` グループ（`3227-3234` 付近）に、最小幅の `NumericUpDown` とソート方向の `CheckBox`/`ComboBox` を追加。  
   値を `Search_Click` のクラスタ処理メソッドへ渡す。  
   ソートは `Frames = Frames.OrderByDescending(f => f.ClusterWidth).ThenBy(f => f.FrameNum).ToList()` のように、クラスタ単位の幅→フレーム順で並べるのが自然。

### 重要な注意点

- 現状の `Frames` は**フィルター通過後の結果だけ**である。検索ループは不一致フレームを `continue` で捨てている（例: `MainForm_Core.cs:49-50`, `94-95`, `278-279`）。そのため「リスト上で隣接」＝「実際に連続したフレーム」とは限らない。厳密に「連続する色フレーム」をクラスタ化したいなら、`FrameNum` の差を見る必要がある。フィルターで落ちたフレームの情報は現在保持されていないため、表示後の後処理だけでは復元できない。
- Gen7はNPCの `frameadvance` によりフレーム番号が飛ぶことがある（`MainForm_Core.cs:258-270`, `432-435`, `517-520`）。「連続」の定義を「`FrameNum` が+1」「同一リアルタイム区間」「リスト隣接」のどれにするか決める必要がある。
- 同じ `FrameNum` に複数結果が並ぶ経路（釣り・TimelineLeap・遅延候補など、例: `MainForm_Core.cs:507`, `675`）があるため、同一フレームを1幅として数えるか別行として数えるかも決める必要がある。
- `Frame.Formatted` はセル装飾のキャッシュ（`Controls/Frame.cs:9`, `MainForm.cs:1771-1791`）だが、検索ごとに `getsetting` が `Frames` を作り直す（`MainForm.cs:1233-1234`）ので、バインド前に並べ替えても問題ない。
