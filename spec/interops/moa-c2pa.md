# MoA ↔ C2PA Interop Draft v0.3

**目的**

* 画像/映像/音声を中心とする **C2PA** の *provenance manifest* と、
  文書/データ（JSON, Markdown, PDF, STEP 等）を対象とする **MoA** を**相互変換**・**共存**できるようにする。
* 既存署名（CMS/JWS, PAdES/XAdES）と**互換**を維持し、**ブラウザ/CLIで検証**可能にする。

## 1. ドメインモデル対応

| 概念         | C2PA                                              | MoA                                                    | 備考                            |
| ---------- | ------------------------------------------------- | ------------------------------------------------------ | ----------------------------- |
| 目録（マニフェスト） | `manifest.c2pa`（claim + assertions + ingredients） | `manifest.json`（artifacts + signatures + transparency） | どちらも JSON ベース。C2PA は JSON-LD。 |
| 対象ファイル     | asset（主コンテンツ）＋副次（ingredients）                     | `artifacts[]`（`role: data/render/aux/trust`）           | MoA は data/render を明示。        |
| ハッシュ       | `hash` / `alg`（assertion/ingredient 内）            | `artifacts[].hash.{alg,value}`                         | SHA-256/384/512 を共通集合として推奨。   |
| 署名         | `signature`（JWS/CMS）                              | `signatures[]`（cms-detached/jws-detached/pades/xades）  | detached/embedded を明示化（MoA）。  |
| 証明者        | X.509 or DID                                      | X.509 or JWKS/DID                                      | どちらも PKI/DID を想定。             |
| 履歴         | `assertions`（編集・生成履歴）                             | `artifacts[].linkedTo`（論理関係）＋`transparency.log`        | MoA は履歴を薄く、透明性ログで補完。          |
| 透明性ログ      | provenance chain（Merkle）                          | `transparency.{log,entry}`                             | Rekor / OpenTimestamps 等で代替可。 |

## 2. 変換プロファイル（Profile）

* **C2PA→MoA**：`c2pa-to-moa-basic`

  * 画像/動画の C2PA manifest から、MoA の `artifacts/signatures` に落とす。
* **MoA→C2PA**：`moa-to-c2pa-basic`

  * 文書中心（JSON/PDF/Markdown）の MoA から、C2PA manifest（JSON-LD）を合成。

> 注：両方向とも **最小情報保持**を優先し、失われる意味（例：C2PA特有の編集履歴詳細）は `notes` に格納。

## 3. C2PA → MoA：マッピング表

| C2PA フィールド                         | MoA フィールド                                   | 変換規則                                                                       |
| ---------------------------------- | ------------------------------------------- | -------------------------------------------------------------------------- |
| `assertions[].instanceID`          | `artifacts[].id`                            | `asset` は `data:main` or `render:*` に割当。                                   |
| `assertions[].hash.value`          | `artifacts[].hash.value`                    | base64url/hex を保持（MoAはどちらも許容）。                                             |
| `assertions[].hash.alg`            | `artifacts[].hash.alg`                      | `sha256/384/512` に正規化。                                                     |
| `signature.type`                   | `signatures[].format`                       | `jws`→`jws-detached` / `cms`→`cms-detached`（埋込は `render.pdf` などに `pades`）。 |
| `signature.signatureValue`         | `signatures[].path` or embed                | C2PAが内包する場合、MoA では **別ファイル**に分離するか `render.pdf` に埋め込みのまま扱う。                |
| `credentialIssuer`                 | `signatures[].pubkey`                       | `org-cert.pem` または `jwks.json` へ写像。                                        |
| `provenance.log`                   | `transparency.log`                          | URL を移送。エントリIDがあれば `transparency.entry`。                                   |
| `ingredients[]`                    | `artifacts[]`（`role: aux`）                  | 依存ファイルを `aux` として登録。                                                       |
| `claimGenerator` / `softwareAgent` | `artifacts[].notes` or `signatures[].notes` | 付加情報として保持。                                                                 |

### 3.1 変換アルゴリズム（擬似）

1. `manifest.c2pa` をパース。
2. *主コンテンツ* を `artifacts[id="render:*" or "data:main"]` に割当。
3. すべてのハッシュを `artifacts[].hash` に転写。
4. 署名が**内包**なら：

   * PDF/MP4 等はそのまま `pades`/`cms-embedded` 扱い（MoAでは `format` を `pades` 推奨）。
   * それ以外は署名を分離して `.sig` ファイルに**抽出**（ツールに依存）。
5. 公開鍵/DID を `signatures[].pubkey` に設定。
6. 透明性ログがあれば `transparency` に写す。
7. JSON を `manifest.json`（MoA）に保存。必要なら `manifest.json.jws` を作成（self-sign）。

## 4. MoA → C2PA：マッピング表

| MoA フィールド                   | C2PA フィールド                          | 変換規則                                               |
| --------------------------- | ----------------------------------- | -------------------------------------------------- |
| `artifacts[id="data:main"]` | `assertions[].asset`                | MoAの data/render 役割から C2PA の asset/ingredient を推定。 |
| `artifacts[].hash`          | `assertions[].hash`                 | alg/value をそのまま転写。                                 |
| `signatures[].format`       | `signature.type`                    | `cms-detached`→`cms`、`jws-detached`→`jws`。         |
| `signatures[].path`         | `signature.signatureValue`          | C2PAでは**内包**推奨。Detached の場合は `claim` に参照URLを残す。    |
| `signatures[].pubkey`       | `credentialIssuer` / `claim.issuer` | X.509→`credentialIssuer`、JWKS/DID→`issuer`。        |
| `transparency.*`            | `provenance.log`                    | URL/entry を移送。                                     |
| `i18n[].title/summary`      | `assertions[].labels`               | 多言語ラベルに展開。                                         |

### 4.1 変換アルゴリズム（擬似）

1. `manifest.json`（MoA）をパース。
2. `artifacts` から **主対象**（`data:main` か `render:*`の主）を決定。
3. `signatures[]` の最も強い署名（例：`pades` or `cms-detached`）を選び、C2PAの `signature` に内包（あるいは参照）。
4. `pubkey` を X.509（PEM）なら `credentialIssuer` に、JWKS/DIDなら `issuer` に設定。
5. 透明性ログは `provenance.log` に写す。
6. JSON-LD コンテキスト（`@context`）を付与し、C2PA schema に整形。
7. `manifest.c2pa` として保存。

## 5. カノニカル化（Canonicalization）とハッシュ

* **共通原則**：

  * テキスト系（JSON/Markdown/HTML）は**バイト列**に対してハッシュ。
  * HTML は **ビルド済み最終形**（minify後）を固定。
  * PDF/MP4 などはファイル全体を対象。
* **推奨アルゴリズム**：`sha-256`（最低）、長期は `sha-512` 併置。
* **改行/エンコード**：UTF-8 LF に正規化（MoAガイドライン）。
* **JSON-LD（C2PA）**：生成時は *必ず同一ソフト/設定* により安定化。相互変換では**元のダイジェストを尊重**。

## 6. セキュリティ／信頼

* **公開鍵**：X.509（PEM）推奨。DID/JWKS も可（MoA は URL を `pubkey` に掲載）。
* **時刻**：必要に応じ `tsa`（RFC 3161）。C2PA の `claim` 時刻がある場合は尊重。
* **失効**：MoA 側の `trust/manifest.json`（revoked_keys）を C2PA では `revocationList` or `status` に写像。
* **二重署名**：自治体＋第三者監査は、`signatures[]` を複数設置（MoA）。C2PA では複数 `signature` chain。

## 7. 互換テスト（相互検証）

### 7.1 C2PA → MoA → C2PA

1. 既存 C2PA 付き JPEG/MP4 を用意。
2. 変換器 `c2pa2moa` で `manifest.json` を生成。
3. 逆変換 `moa2c2pa` を適用。
4. **ハッシュ一致**＆**署名検証成功**を確認（誤差：履歴の注釈等は許容）。

### 7.2 MoA → C2PA → MoA

1. JSON/PDF/Markdown＋CMS署名のセットから `manifest.c2pa` を生成。
2. 再び MoA へ戻し、**原ファイルのダイジェスト**が一致することを確認。

## 8. 参考サンプル（断片）

### 8.1 C2PA-ish（簡略）

```json
{
  "claim": {
    "asset": "render/notice.pdf",
    "issuer": "https://example.org/trust/org-cert.pem",
    "created": "2025-11-02T09:00:00Z"
  },
  "assertions": [
    {
      "label": "asset",
      "hash": {"alg":"sha256","value":"ab...90"}
    }
  ],
  "signature": {
    "type": "jws",
    "signatureValue": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXUyJ9..."
  }
}
```

### 8.2 MoA（対応）

```json
{
  "version": "0.9",
  "issuer": {"name":"example.org"},
  "issuedAt": "2025-11-02T09:00:00Z",
  "artifacts": [
    {"id":"render:pdf","role":"render","path":"render/notice.pdf","mime":"application/pdf","hash":{"alg":"sha256","value":"ab...90"}}
  ],
  "signatures": [
    {"format":"jws-detached","target":"render:pdf","path":"render/notice.pdf.jws","pubkey":"trust/org-cert.pem","alg":"rs256"}
  ]
}
```

## 9. 既知の差分と限界

* **履歴の粒度**：C2PA の詳細編集履歴は MoA に完全移植しにくい（`notes` 退避）。
* **埋込署名**：C2PAは内包志向、MoAは detached を基本（PAdES/ISOBMFFは内包を尊重）。
* **JSON-LD**：C2PA のコンテキスト再構成は実装依存。相互変換時はダイジェストの整合を最優先。

## 10. 実装タスク（最小）

* `packages/c2pa2moa`: C2PA manifest → MoA の変換（Node/TS）
* `packages/moa2c2pa`: MoA → C2PA manifest の変換（Node/TS）
* `apps/verifier`: MoA/C2PA どちらも検証できるブラウザUI（SvelteKit）
* `tests/fixtures`: JPEG/MP4 + C2PA, JSON/PDF + CMS のフィクスチャ

## 付録A：変換器の雛形（Node/TS 擬似コード）

```ts
type C2PA = { claim: any; assertions: any[]; signature: any; provenance?: any };
type MoA = { version: "0.9"; issuer: any; artifacts: any[]; signatures: any[]; transparency?: any };

export function c2paToMoa(c2pa: C2PA): MoA {
  const artifacts = extractArtifactsFromC2PA(c2pa);
  const signatures = mapSignatures(c2pa);
  const transparency = mapTransparency(c2pa);
  return {
    version: "0.9",
    issuer: { name: deriveIssuerName(c2pa) },
    issuedAt: c2pa.claim?.created,
    artifacts,
    signatures,
    transparency
  };
}
```

### ライセンス

* 本仕様ドラフト：CC BY 4.0
* 参考実装コード：MIT
