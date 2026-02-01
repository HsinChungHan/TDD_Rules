# TDD Rules 規範文件目錄

本目錄包含所有 TDD（技術設計文件）生成與維護的規範文件，按類別組織如下：

---

## 📁 目錄結構

### 01_core/ - 核心架構規範（最高優先級）

定義整體架構的分層、職責與依賴方向，是所有規範的基礎。

- `tdd_layers_and_responsibilities.md` - **最高優先級**
  - 定義各 Layer 的職責與依賴方向
  - 規範：`UI → Feature → UseCase → Repository → Client → API`
  - 禁止越層呼叫規則

---

### 02_design/ - 設計規範

定義如何從 Mermaid Sequence Diagram 推導出模組設計。

- `tdd_usecase_consolidation_rules.md` - UseCase 收斂規則
  - 以 Domain 行為為切分依據
  - UseCase 命名規範
  - 避免 UI 綁定

- `tdd_module_consolidation_rules.md` - Module 收斂規則
  - Repository / Client / API 收斂原則
  - Feature 收斂原則
  - 以 Domain 邊界為主

- `tdd_sequence_and_mermaid_rules.md` - 序列圖與 Mermaid 規範
  - View 拆圖規範（Data Initialization / Data Interaction / Structural Navigation）
  - sequenceDiagram 的 3-box 結構規範
  - Note 中文規範與精簡原則
  - Mermaid 安全輸出規範

- `tdd_architecture_diagram_rules.md` - 架構圖規範
  - 架構圖拆解規則
  - Flowchart 格式規範
  - Protocol 標記方式
  - 表格優先原則

---

### 03_structure/ - TDD 結構規範

定義 TDD 文件的章節結構與內容組織。

- `tdd_domain_api_test_and_structure.md` - TDD 結構定義
  - TDD 章節結構定義（00-12 章節）
  - Domain Model / Entity / Value Object 定義
  - API Mapping 規範
  - Test Scenarios 推導規範
  - 輸出文件存放規則

---

### 04_workflow/ - 工作流程規範

定義從 PRD 到 TDD 到 Ticket 的完整工作流程。

- `tdd_workflow_from_prd_to_tdd.md` - 完整工作流程
  - 四個階段：需求分析 → Input 資料產生 → TDD 生成 → Ticket 生成
  - 各階段的工作內容、產出、估時

- `tdd_input_processing_rules.md` - Input 資料處理規範
  - Input 目錄結構解析
  - Package 層級處理規範（external/internal 判斷）
  - 跨 Package 通訊規範
  - WebSocket 訂閱處理規範
  - YAML Flow Spec 到 TDD 轉換規範
  - 多流程整合規範

- `tdd_ticket_generation_and_estimation.md` - Ticket 生成與估時規範
  - Ticket 生成原則（按 Clean Architecture 分層順序）
  - 估時規則（Story Point、工程師等級轉換）
  - Ticket 內容結構（中英雙語版本要求）
  - 複雜度判斷標準

---

### 05_format/ - 格式規範

定義 Markdown 文件的格式規範，確保文件正確渲染。

#### 📁 子目錄結構

- `human_docs/` - 人類可讀版本
  - `tdd_markdown_formatting_rules.md` - 詳細格式規範文檔（含渲染結果示例）

- `machine_readable/` - AI 工具優化版本
  - `markdown_formatting_rules.yaml` - **結構化規則定義（Token 優化，節省 ~76%）**
  - `markdown_formatting_rules.schema.json` - JSON Schema 驗證
  - `README_STRUCTURED_RULES.md` - 使用說明

---

### 06_tools/ - 工具與輔助規範

提供工具使用指南與輔助規範。

- `mermaid/common_mermaid_modifications.md` - Mermaid 修改指南
  - Box 語法分組 Participants
  - Rect 語法標註時間段
  - 新增 Participants、條件分支、註解
  - Mermaid 語法快速參考

---

### 07_transformation/ - 文檔轉化規則 🆕

定義如何將人類可讀的 Markdown 文檔轉換為 AI 工具優化的 YAML 格式。

- `md_to_yaml_transformation_rules.yaml` - **MD 轉 YAML 轉化規則（主要文件）**
  - 6 個轉化階段：分析 → 設計 → 提取 → 優化 → Schema → 輸出
  - Token 優化策略（目標節省 ≥ 70%）
  - 可作為 Cursor Skill 索引使用
  - 完整轉換範例

- `md_to_yaml_transformation_rules.schema.json` - JSON Schema 驗證
- `README.md` - 使用說明與流程圖

**適用場景**：
- 將規則文檔結構化以供 AI 工具使用
- 節省 Token 用量
- 支持自動驗證和修復

---

## 📋 規範優先級

規範文件按以下優先順序應用：

1. **01_core/tdd_layers_and_responsibilities.md**（最高優先級）
2. **02_design/tdd_usecase_consolidation_rules.md**
3. **02_design/tdd_module_consolidation_rules.md**
4. **02_design/tdd_sequence_and_mermaid_rules.md**
5. **03_structure/tdd_domain_api_test_and_structure.md**
6. **04_workflow/tdd_ticket_generation_and_estimation.md**

---

## 🔗 相關文件

- `.cursorrules` - Cursor IDE 規則配置，引用本目錄下的所有規範
- `Input/` - Input 資料目錄（Mermaid、Description、YAML Flow Spec）
- `output/` - TDD 文件輸出目錄

---

## 📝 使用說明

1. **生成 TDD 文件時**：
   - 必須遵循所有相關規範文件
   - 按照優先級順序應用規則
   - 如有衝突，以優先級高的規範為準

2. **修改規範時**：
   - 更新規範文件後，需同步更新 `.cursorrules`
   - 確保向後兼容性（如適用）

3. **新增規範時**：
   - 根據規範類型放入對應的資料夾
   - 更新本 README.md 說明文件

---

**最後更新**：2026-01-30
# TDD_Rules
