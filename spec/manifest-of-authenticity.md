# Manifest of Authenticity（MoA）草案 v0.95  
**Manifest of Authenticity Specification / Draft 2025-11**  
> “Who signed what — and when.”

## 1. 目的と背景

本仕様「Manifest of Authenticity（MoA）」は、  
文書・データ・構造モデル・マルチメディアなど、  
多様なデジタル資産を**統一された真正性マニフェスト（authenticity manifest）** として記述し、  
**誰が（Who）・何に（What）・いつ（When）** 署名したかを証明可能にすることを目的とします。

### 1.1 設計理念

| 原則 | 内容 |
|------|------|
| **オープン構造** | JSON / Markdown / PDF / STEP / HTML など任意のデータ形式に対応 |
| **分離署名原則** | Detached署名（JWS/CMS）を基本とし、内包署名（PAdES等）も許容 |
| **法制度整合** | 電子署名法・eIDAS・NIST SP800-63・ETSI AdES に準拠可能 |
| **長期検証性** | 透明性ログ＋タイムスタンプにより将来検証を保証 |
| **相互運用性** | C2PA / AdES / ISO10303 / WebCrypto と構造互換 |

## 2. MoAの三要素モデル：3A Principle

| 要素 | 証明対象 | 技術的担保 | MoA対応フィールド |
|------|-----------|-------------|--------------------|
| **Who** | 署名者の真正性 | 公開鍵・証明書 | `issuer`, `signatures[].pubkey` |
| **What** | 対象データの整合性 | ハッシュ値 | `artifacts[].hash` |
| **When** | 署名時刻の真正性 | タイムスタンプ／透明性ログ | `transparency.tsa`, `transparency.log` |

> ✅ 署名（Who）＋ハッシュ（What）＋時刻証明（When）＝  
> 完全なデジタル真正性トライアングル。

## 3. データモデル（Schema v0.95）

```json
{
  "version": "0.95",
  "issuer": {
    "name": "Example Organization",
    "url": "https://example.org",
    "contact": "contact@example.org"
  },
  "issuedAt": "2025-11-02T09:00:00Z",
  "artifacts": [
    {
      "id": "data:main",
      "role": "render",
      "path": "docs/notice.pdf",
      "mime": "application/pdf",
      "hash": {
        "alg": "sha256",
        "value": "b1f3a3a..."
      }
    }
  ],
  "signatures": [
    {
      "format": "jws-detached",
      "target": "data:main",
      "path": "docs/notice.pdf.jws",
      "alg": "rs256",
      "pubkey": "trust/org-cert.pem",
      "tsaRef": "tsa-001"
    }
  ],
  "transparency": {
    "log": "https://rekor.example.org",
    "entry": "uuid-1234-abcd",
    "tsa": {
      "id": "tsa-001",
      "type": "rfc3161",
      "url": "https://tsa.example.org",
      "token": "base64-timestamp-token",
      "verifiedAt": "2025-11-02T09:13:45Z"
    }
  },
  "trust": {
    "revoked_keys": [],
    "policies": ["RFC7515", "ETSI EN 319 142", "RFC3161"]
  },
  "notes": "Official statement issued by Example Org under digital signature"
}
````

## 4. 検証フロー（拡張）

1. **マニフェスト取得**

   * `manifest.json` または `manifest.json.jws` をロード。

2. **ハッシュ検証（What）**

   * 各 `artifacts[].hash` を再計算し、一致を確認。

3. **署名検証（Who）**

   * `signatures[]` の署名を公開鍵で検証（JWS/CMS/PAdES対応）。

4. **時刻証明検証（When）**

   * `transparency.tsa.token` を確認。
   * RFC3161またはOpenTimestampsクライアントで署名時刻を照合。
   * `verifiedAt` が `issuedAt` ±許容範囲内であることを確認。

5. **透明性ログ照合**

   * Rekor／Git Commit／Merkle Tree等で改ざん履歴を照合。

6. **結果出力**

   ```
   ✅ 署名者確認済み（発行: Example Org）
   ✅ 内容一致（ハッシュ整合）
   ✅ 時刻証明検証済（2025-11-02T09:13:45Z）
   ```

## 5. タイムスタンプ要素（`tsa`）の定義

| フィールド        | 型        | 説明                                  |
| ------------ | -------- | ----------------------------------- |
| `id`         | string   | 一意識別子。`signatures[].tsaRef`と対応。     |
| `type`       | string   | `rfc3161`, `ots`, `rekor`, `git` 等。 |
| `url`        | string   | TSAまたは透明性ログのエンドポイント。                |
| `token`      | string   | Base64エンコードされた時刻証明データ。              |
| `verifiedAt` | datetime | 署名時刻（TSA検証完了時点の時刻）。                 |

### 5.1 タイムスタンプ方式比較

| タイプ                        | 特徴             | 法的地位                     | 適用例           |
| -------------------------- | -------------- | ------------------------ | ------------- |
| **RFC3161**                | ETSI／eIDAS正式仕様 | Qualified Timestamp（QTS） | 行政／報道発表文書     |
| **OpenTimestamps (OTS)**   | 分散ブロックチェーン証明   | 技術的証跡（非法定）               | 市民署名／教育用途     |
| **Rekor Transparency Log** | ソフトウェア署名連携     | 監査／開発用                   | DevOps, CI/CD |
| **Git Commit Hash**        | 簡易ローカル証跡       | 非公式（証跡）                  | 教育・内部ログ       |

## 6. 相互運用性と標準対応

| 標準                          | 対応フィールド                                     | MoA構成要素 |
| --------------------------- | ------------------------------------------- | ------- |
| **RFC 5652** (CMS)          | `signatures[].format`                       | 文書署名    |
| **RFC 7515** (JWS)          | `signatures[].format`                       | Web署名   |
| **RFC 3161** (TSA)          | `transparency.tsa`                          | 時刻証明    |
| **ETSI EN 319 142** (PAdES) | `signatures[].format: pades`                | PDF署名   |
| **C2PA 2.x**                | `artifacts[].hash` / `issuer` / `signature` | メディア署名  |
| **ISO 10303-242** (STEP)    | `linkedTo`                                  | 構造データ対応 |

## 7. 実装ガイドライン

| 要素    | 推奨実装                                | 備考         |
| ----- | ----------------------------------- | ---------- |
| 署名    | panva/jose（Web）／OpenSSL（CLI）        | Detached推奨 |
| 時刻証明  | DSS TSA Server／OpenTimestamps／Rekor | 長期検証に必須    |
| 透明性ログ | Git Commit / Rekor / Merkle Tree    | 改ざん追跡      |
| 検証UI  | SvelteKit + WebCrypto + Web Worker  | オフライン検証対応  |

## 8. 想定ユースケース

| 分野     | 具体例            | 利用形式                      |
| ------ | -------------- | ------------------------- |
| 公共情報   | 自治体発表、訂正文、告知   | PDF + manifest.json + TSA |
| 報道／調査  | 調査報告、訂正履歴      | JSON + Markdown + Rekor   |
| 科学／研究  | 実験記録、公開データ     | JSON + OTS                |
| 教育／市民  | 学習教材、検証演習      | HTML + GitTime            |
| 工学／BIM | STEP/IFC モデル検証 | linkedTo + RFC3161        |

## 9. サンプル構成

```
📁 docs/
 ├── manifest-of-authenticity.md
 ├── interops/moa-c2pa.md
 ├── legal-and-oss-report.md
 ├── examples/
 │   ├── notice.pdf
 │   ├── notice.pdf.jws
 │   ├── manifest.json
 │   └── tsa.token
 └── trust/
     ├── org-cert.pem
     ├── revoked.json
     └── policies.yml
```

## 10. バージョン履歴

| バージョン    | 日付          | 主な変更点                                  |
| -------- | ----------- | -------------------------------------- |
| 0.9      | 2025-10     | 初稿。C2PA互換・透明性ログ統合。                     |
| **0.95** | **2025-11** | **タイムスタンプ機能（TSA / OTS / Rekor）を正式追加。** |
| 1.0（予定）  | 2026-Q1     | eIDAS QTS対応／LTV署名正式対応版。                |

## 11. 参考規格・文献

* RFC 5652 — Cryptographic Message Syntax (CMS)
* RFC 7515 — JSON Web Signature (JWS)
* RFC 3161 — Time-Stamp Protocol (TSP)
* ETSI EN 319 142 — PAdES
* ETSI EN 319 422 — Timestamping Services
* ISO 10303-242 — STEP AP242
* C2PA Specification v2.0
* eIDAS Regulation (EU)
* 電子署名法（日本）
* NIST SP 800-63C Digital Identity Guidelines

## 12. ライセンスと免責

* **仕様書:** CC BY 4.0
* **実装コード:** MIT
* **免責:** 本仕様はドラフト段階の技術提案であり、
  法的拘束力を持つ正式標準ではありません。
  公的利用には、適格TSA／QTSPとの連携が推奨されます。

> 🕊️ *“Integrity is not a state — it’s a timeline.”*
> — Manifest of Authenticity v0.95
