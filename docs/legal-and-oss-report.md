# Web署名の法的位置づけと主要OSS比較レポート  
**Digital Signature Standards Compliance Report**



## 1. 概要

本レポートは、  
**Web技術で実装されるデジタル署名（Web Signature）** が  
法制度・技術標準の両面でどのように位置づけられているかを比較し、  
**MoA（Manifest of Authenticity）** に適用するための整合方針を提示します。



## 2. 国際的な法的位置づけの比較

| 規格・法体系 | 主な管轄 | コア文書 | 法的効果 | MoA との関係 |
|---------------|-----------|-----------|-------------|---------------|
| **EU eIDAS Regulation** | 欧州連合 | Regulation (EU) No 910/2014 | 署名の法的有効性を明文化。Qualified eSignature (QES) は手書き署名と同等。 | MoA は「Advanced eSignature」相当として整合可能。CAdES/XAdES/PAdES と互換。 |
| **US NIST SP 800-63A/B/C** | 米国連邦政府 | Digital Identity Guidelines | 「信頼された認証／署名プロセス」定義。署名はID Assurance Level (IAL/AAL/FAL) に依存。 | MoA は FAL2-3（高信頼）水準に対応。JWT / JWS形式は直接整合。 |
| **日本 電子署名法（2000年施行）** | 総務省／法務省 | 電子署名及び認証業務に関する法律 | 「本人による電子的な意思表示」「改ざん防止性」が要件。 | MoA の `issuer` および `signatures[]` が要件を満たす。特定認証業務制度との整合可。 |
| **ETSI EN 319 142 (PAdES)** | ETSI（欧州電気通信標準機構） | Advanced Electronic Signatures for PDF | PDF署名の標準。時刻・OCSP・CRLなどの長期検証要件を定義。 | MoA の `format: pades` に準拠。 |
| **C2PA Specification 2.x** | Coalition for Content Provenance | JSON-LDマニフェストと署名構造 | コンテンツの出自と改ざん防止を記述。 | MoA は C2PA と相互変換可能（[Interop Draft](../spec/interops/moa-c2pa.md) 参照）。 |



## 3. 各法体系の特徴と対応マップ

### 3.1 EU eIDAS Regulation

- **署名の3段階分類**  
  - Electronic Signature（一般）  
  - Advanced Electronic Signature（AdES）  
  - Qualified Electronic Signature（QES）

| 要件 | MoA対応 | 備考 |
|------|-----------|------|
| 署名者一意識別 | `issuer.name` / `issuer.url` / 公開鍵 | DIDやX.509で代替可能 |
| 署名者のみが署名 | 秘密鍵管理（ローカル署名） | QESで必要な認定CAによる証明 |
| 署名後の改ざん検知 | `artifacts[].hash` + detached署名 | AdES条件を満たす |
| 長期検証 | `transparency.log` + `tsa` | ETSI EN 319 142対応可能 |

> ✅ MoAは「Advanced Electronic Signature (AdES)」相当。  
> Qualified Trust Service Provider (QTSP) による拡張も可能。



### 3.2 米国 NIST SP 800-63 シリーズ

| 文書 | 内容 | MoA との関係 |
|------|------|---------------|
| **SP 800-63A** | 身元証明（Identity Proofing） | `issuer` や署名鍵発行者に該当 |
| **SP 800-63B** | 認証（Authentication） | 鍵管理・署名操作のセキュリティに対応 |
| **SP 800-63C** | フェデレーション（Assertion） | JWS / JWT と直接整合（`signatures[].format: jws-detached`） |

> ✅ MoA の JWS署名は NIST FAL2〜3 相当
> 実装上は panva/jose などの OSS ライブラリで完全対応



### 3.3 日本 電子署名法

#### 第2条（定義）
> 「電子署名」とは、電磁的記録（電子データ）に記録された情報について、  
> その作成者が**当該情報を作成したことを示すために行う措置**であって、  
> かつ、その情報が改ざんされていないことを確認できるものをいう。

#### MoA の対応

| 要件 | 実装要素 |
|------|-----------|
| ① 本人の意思表示 | `issuer` に署名者情報を明記（X.509/DID/JWKS） |
| ② 改ざん検出性 | `artifacts[].hash` と `signatures[]` により保証 |
| ③ 技術的信頼性 | `transparency.log` と Git commit 記録で補強 |
| ④ 長期保存 | OpenTimestamps / Rekor / ETSI準拠TSAにより対応可能 |

> ✅ MoAは日本法の「電子署名」の定義を完全に満たす。  
>  認定認証業務との組み合わせで「特定電子署名」として扱える。



## 4. 実装済み OSS 署名サーバ／ライブラリ比較

| 名称 | 管轄／開発主体 | 主な技術 | 強み | MoAとの整合 |
|------|----------------|------------|---------|----------------|
| **DSS (Digital Signature Service)** | 欧州委員会（EU） | Javaベース、ETSI AdES完全実装 | 署名形式豊富（CAdES, XAdES, PAdES）、QES対応 | PAdES連携、AdES互換として使用可 |
| **Sigstore (Fulcio + Rekor)** | Linux Foundation / Google / RedHat | OIDC署名＋透明性ログ（Rekor） | 開発者署名に最適。短期鍵＋ログ保証。 | `transparency.log` に直接対応。MoAと高整合。 |
| **panva/jose** | Node.js OSSコミュニティ | JWS / JWE / JWT 実装 | 軽量・Webネイティブ。ブラウザ利用可。 | `signatures[].format: jws-detached` に完全一致。 |
| **OpenTimestamps** | Bitcoin / 独立コミュニティ | タイムスタンプ（Merkle） | 時刻の第三者証明。低コスト。 | `transparency.tsa` として利用可。 |
| **Adobe Acrobat / Cloud Signature Consortium** | 商用（Adobe, ETSI） | PAdES / XAdES | 高信頼PDF署名。 | `format: pades` としてMoA構造に内包可能。 |



## 5. OSS技術適合表（MoAフィールド対応）

| MoA フィールド | DSS | Sigstore | jose-libs | OpenTimestamps |
|-----------------|-----|-----------|------------|----------------|
| `signatures[].format` | `pades/xades` | `jws` | `jws` | - |
| `signatures[].alg` | RSA/ECDSA | ECDSA (ES256) | 任意 (RS256/ES256) | - |
| `signatures[].path` | 内包/外部 | detached | detached | - |
| `transparency.log` | - | ✅ Rekor API | - | - |
| `transparency.tsa` | ETSI TSA | - | - | ✅ |
| `trust.revoked_keys` | ✅ CRL/OCSP | - | - | - |



## 6. MoA 実装方針（法制度・技術両立）

| 項目 | 方針 |
|------|------|
| **基準法整合** | 電子署名法第2条＋eIDAS AdESに準拠 |
| **署名形式** | JWS (Web向け) ／ CMS (文書向け) ／ PAdES (PDF向け) |
| **検証互換性** | DSS, jose-libs, WebCrypto, OpenSSL で相互検証可能 |
| **透明性** | Rekor / OpenTimestamps / Git Commit Hash 併用 |
| **信頼源管理** | 公開鍵／失効リストを MoA `trust/` 内に配置 |
| **長期保存** | ETSI LT/LTA形式への拡張を計画 |



## 7. 法的適用上の考慮事項

- **日本国内利用**  
  MoA署名文書は「電子署名法第2条の電子署名」として扱える。  
  公的手続きで用いる場合、**特定認証業務の証明書**を使用すればQES相当。

- **EU圏利用**  
  AdES / QES相当署名として、**ETSI EN 319 142 (PAdES)** による整合が推奨。  
  DSSを使用すれば法的互換性が確保される。

- **米国利用**  
  NIST 800-63C の FAL2 署名（JWS）と同等レベル。  
  OpenID Connect と組み合わせると WebAuthn連携が容易。
  


## 8. 統合的評価

| 観点 | DSS | Sigstore | jose-libs | MoAとの整合性 |
|------|------|-----------|-------------|-----|
| 法制度適合 | ✅ eIDAS準拠 | ⚪ 準拠外（開発者中心） | ⚪ 国内法適合 | ✅ |
| Web連携性 | △ | ✅ | ✅ | ✅ |
| 長期検証性 | ✅ | ⚪（短期鍵） | ⚪ | ✅ |
| OSS活発度 | ⚪ | ✅ | ✅ | ✅ |
| 総評 | 官公庁・PDF用途に最適 | DevOps／市民発信向け | 軽量・教育用途 | MoAが全領域を統合可能 |




## 9. 結論と提言

1. **法的整合性:**  
   MoAは、eIDAS AdES・日本電子署名法・NIST FAL2の要件を同時に満たす。  
   → Web・文書・構造データを問わず「法的有効性のある署名」を提供可能。

2. **OSS基盤:**  
   DSS（法的基盤）＋Sigstore（透明性）＋jose-libs（Web署名）の  
   ハイブリッド構成を推奨。

3. **透明性・公開検証性:**  
   公開鍵／署名ログを誰もが自ら検証可能であることが、デジタル真正性基盤の核心。  
   MoA は「公的アクセス可能な真正性層」として、検証コストを社会的に分散する。
   


## 10. 参考文献

- Regulation (EU) No 910/2014 (eIDAS Regulation)  
- ETSI EN 319 142 (PAdES)  
- RFC 5652 — Cryptographic Message Syntax  
- RFC 7515 — JSON Web Signature (JWS)  
- NIST SP 800-63A/B/C  
- 電子署名及び認証業務に関する法律（日本）  
- Sigstore Project Documentation  
- EU DSS Reference Implementation (EC DIGIT)  
- panva/jose Library (Node.js)  
- OpenTimestamps Whitepaper



> 🕊️ *「信頼は、閉ざされたシステムからではなく、誰もが検証できる透明性から生まれる。」*  
> — MoA Legal & OSS Report 2025
