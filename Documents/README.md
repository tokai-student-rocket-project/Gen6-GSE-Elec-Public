# Documents (ドキュメント一覧)

本ディレクトリは、第6世代 Ground Support Equipment (Gen6-GSE) の設計資料、運用マニュアル、ソフトウェア仕様、開発ドキュメントを管理しています。

---

## 📁 ディレクトリ構成

```text
Documents/
├── README.md                      # 本ドキュメント（目次・総合案内）
├── Manuals/                       # システム仕様・電装運用マニュアル
├── Software/                      # 通信プロトコル・制御シーケンス・ライブラリ仕様
├── Sensor/                        # 圧力センサ（VESIM10）マニュアル・較正シート
├── Extensions/                    # 将来拡張（ロケット子機追加）
├── Development/                   # ハードウェア開発資料（回路図・図面・パーツリスト）
├── Pictures/                      # 外観写真・安全審査写真・ギャラリー
└── QR/                            # プロジェクト用QRコード
```

---

## 📚 ドキュメント一覧

### 1. [Manuals/](./Manuals/) - システム仕様・運用マニュアル
- **[Specification.md](./Manuals/Specification.md)**: GSEシステム仕様書（ランチコントローラー／サテライトコントローラーの外形、電源、端子配置、部品仕様）
- **[Gen6GSEManual-Elec.md](./Manuals/Gen6GSEManual-Elec.md)**: GSE電装マニュアル（現場配線工程、電源投入手順、チェックリスト）

### 2. [Software/](./Software/) - 通信・制御ソフトウェア仕様
- **[AutoSequence.md](./Software/AutoSequence.md)**: 自動シークエンスタイミングの考え方（充填・点火シーケンスのステートマシン設計と解説）
- **[Communication_Guide.md](./Software/Communication_Guide.md)**: 通信システム解説ガイド（Satellite ↔ Launch 間のRS485/MsgPacketizer通信概要）
- **[library_guide.md](./Software/library_guide.md)**: 通信・タスク管理ライブラリについて（MsgPacketizer / TaskManager のAVR環境での制約と対処法）
- **[LaunchController2.0_DemoMode_Guide.md](./Software/LaunchController2.0_DemoMode_Guide.md)**: ランチコントローラー2.0 デモモード解説

### 3. [Sensor/](./Sensor/) - 圧力計測
- **[VESIM10_Manual.md](./Sensor/VESIM10_Manual.md)**: 亜酸化窒素 (N2O) 圧力計測マニュアル（VESIM10 圧力センサの配線・ADS1115 ADC接続・計測手順）
- **[VESIM10_Calibration.xlsx](./Sensor/VESIM10_Calibration.xlsx)**: 圧力センサ較正シート（電流値 mA から圧力 MPa への換算データ）

### 4. [Extensions/](./Extensions/) - 将来拡張・ロードマップ
- **[rocket_node_addition_guide.md](./Extensions/rocket_node_addition_guide.md)**: ロケット搭載用子機（RocketNode）追加手順書

### 5. [Development/](./Development/) - ハードウェア開発資料
- **[PartsList.xlsx](./Development/PartsList.xlsx)**: GSE構成部品パーツリスト (BOM)
- **[ReferenceParts.md](./ReferenceParts.md)**: 参照したデータシート・カタログの一覧
- **[CircuitDiagram/](./Development/CircuitDiagram/)**: 回路図リビジョン履歴PDF
- **[DataFlowDiagram/](./Development/DataFlowDiagram/)**: データフロー図（drawio / png）
- **[Drawing/](./Development/Drawing/)**: 加工図面・ケース寸法図PDF
- **[WireingDiagram/](./Development/WireingDiagram/)**: 配線システム図（drawio）

### 6. メディア・資材
- **[Pictures/](./Pictures/)**: 機体・機材写真、安全審査資料画像、[ギャラリー](./Pictures/Gallery/Gallery.md)
- **[QR/](./QR/)**: プロジェクトリンク用QRコード
