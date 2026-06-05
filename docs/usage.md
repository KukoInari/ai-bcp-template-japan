# 使い方

このリポジトリは、生成AIを使って社内用BCPのたたき台を作るためのテンプレート集です。

## 基本の流れ

1. [company_input_sheet.md](../templates/company_input_sheet.md) を使って会社情報を整理します。
2. [01_company_profile.md](../prompts/01_company_profile.md) で会社情報をAIに整理させます。
3. [02_risk_analysis.md](../prompts/02_risk_analysis.md) でリスクを洗い出します。
4. [03_critical_operations.md](../prompts/03_critical_operations.md) で重要業務を整理します。
5. [04_initial_response.md](../prompts/04_initial_response.md) で初動対応を整理します。
6. [05_bcp_draft.md](../prompts/05_bcp_draft.md) でBCP案を作ります。
7. [06_review_checklist.md](../prompts/06_review_checklist.md) と [review_checklist_template.md](../templates/review_checklist_template.md) で確認します。
8. 最後に、人間が内容を確認し、自社の実情に合わせて修正します。

各ステップでAIが出力した内容は、必要に応じて人間が確認・修正し、次のステップの入力として使ってください。

## 入力時の注意

- 実在企業の機密情報を公開AIに入力しないでください。
- 顧客名、個人名、契約金額、未公開情報、認証情報は入力しないでください。
- 必要に応じて、仮名、分類、概要に置き換えてください。
- AIの出力結果を、そのまま正式文書として使わないでください。

## 確認すべきこと

- 会社概要が最新か
- 想定リスクが所在地や業種に合っているか
- 重要業務の優先順位が現実的か
- 初動対応を現場担当者が実行できるか
- 連絡先、備蓄、代替手段が最新か
- 最新の公的情報や自治体情報を確認したか

## サンプルの使い方

[samples](../samples/) のファイルは、すべて架空の企業・施設をもとにした例です。自社の情報に置き換える際は、実在の顧客名や機密情報を含めないよう注意してください。
