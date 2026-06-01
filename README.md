# Manifest of Authenticity (MoA)

> *"Who signed what — and when."*

**Manifest of Authenticity (MoA)** は、文書・データ・構造モデル・マルチメディアなど、多様なデジタル資産の **真正性（authenticity）** を統一的に記述するためのオープン仕様です。

「**誰が（Who）・何に（What）・いつ（When）**」署名したかを検証可能にし、ブラウザ・CLI のいずれでも検証できることを目指します。

## 設計理念

- **オープン構造** — JSON / Markdown / PDF / STEP / HTML 等、任意のデータ形式に対応
- **分離署名原則** — Detached 署名（JWS/CMS）を基本、内包署名（PAdES）も許容
- **法制度整合** — 電子署名法（日本）・eIDAS（EU）・NIST SP 800-63（米）・ETSI AdES に準拠可能
- **長期検証性** — 透明性ログ（Rekor / OpenTimestamps）＋ RFC 3161 TSA による将来検証保証
- **相互運用性** — C2PA / AdES / ISO 10303 / WebCrypto と構造互換

## 状況

**Draft v0.95** (2025-11)  /  Target **v1.0** (2026 Q1, eIDAS QTS / LTV 対応)

## 主要ドキュメント

- [📜 MoA Specification (v0.95)](spec/manifest-of-authenticity.md) — 仕様本体
- [🔄 MoA ↔ C2PA Interoperability Draft](spec/interops/moa-c2pa.md) — C2PA 相互運用
- [📘 Legal & OSS Comparison Report](docs/legal-and-oss-report.md) — 法制度整合と OSS 比較

## 参照実装（計画中）

| パッケージ | 内容 |
|---|---|
| `reference/packages/moa-verify/` | TypeScript 検証ライブラリ |
| `reference/packages/c2pa2moa/` | C2PA ↔ MoA 変換 |
| `apps/verifier/` | SvelteKit ベースのブラウザ検証 UI |

## 想定ユースケース

MoA は、デジタルコンテンツの出自と完全性の証明が必要なあらゆる文脈に適用可能です：

- **防災告知の真正性** — 偽の緊急速報・避難指示の検出
- **学術出版の真正性** — 論文・データ引用の改竄追跡
- **報道訂正履歴の透明性** — 訂正経緯の暗号学的な保証
- **公文書の改竄対策** — 公的記録の長期検証可能性
- **市民情報インフラ** — 署名付き告知配信、透明性ログ

特定の応用実装の例として、[civil-defense-jp/civil-signed-bulletin](https://github.com/civil-defense-jp/civil-signed-bulletin)（市民防衛コンテキストでの応用）があります。

## 標準準拠

- **RFC** : 5652 (CMS), 7515 (JWS), 3161 (TSP)
- **ETSI** : EN 319 142 (PAdES), EN 319 422 (Timestamping)
- **ISO** : 10303-242 (STEP AP242)
- **C2PA** : Specification v2.x
- **EU** : eIDAS Regulation
- **US** : NIST SP 800-63A/B/C
- **JP** : 電子署名及び認証業務に関する法律

## ライセンス

| 対象 | ライセンス |
|---|---|
| 仕様書 / ドキュメント | [CC BY 4.0](LICENSE-DOCS) |
| 参照実装コード | [MIT](LICENSE-CODE) |

## メンテナ

Shuji Bonji ([@shuji-bonji](https://github.com/shuji-bonji))

---

> *"Integrity is not a state — it's a timeline."*
> — MoA v0.95
