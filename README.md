# aijob-ai-boss-assistant：AI 老闆助理訓練模板

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-8A2BE2)](https://claude.com/claude-code)
[![GitHub stars](https://img.shields.io/github/stars/AIJobpublic/aijob-ai-boss-assistant?style=social)](https://github.com/AIJobpublic/aijob-ai-boss-assistant/stargazers)

> [English README](README.en.md)

**你也想要一個真的會做事、不是只會回答問題的 AI 助理嗎？** 這是免費、開源的 AI 助理訓練模板，把 AI 訓練成「AI 員工」——主動執行任務、管理你的行事曆與信箱、把大任務拆成可以中途確認的階段，而不是丟一堆選項讓你自己決定。

> 由 [AIJOB](https://aijob.com.tw) 開發，蒸餾自顧問公司內部實際在用的 AI 助理訓練模板

## 為什麼不是又一個系統提示詞範本

網路上很多「AI助理prompt」只是一段系統提示詞，套上去 AI 語氣變了，但行為模式沒變——還是「你問、它答」，交付的是建議不是結果。這套模板不一樣：它教 AI 主動把任務做完、遇到大任務會自己拆成階段讓你逐步確認、重要資訊會寫進檔案而不是只存在對話裡，換一個新對話 session 讀檔案就能接續。

## 這套模板幫你做什麼

- 🎯 **AI 員工人設**：主動執行、給完整方案、有判斷有意見，不是被動聊天機器人
- 📋 **里程碑交付流程**：大任務拆成可 review 的階段，不會等到最後才發現方向錯了
- 🧠 **外部化記憶**：`MEMORY.md` 長期記憶 + 每日紀錄，AI 換新 session 讀檔案就能接續
- 📧 **Google Workspace 整合方法**：Gmail、Calendar、Drive 自動化的實作方式與注意事項
- 🔐 **安全邊界內建**：多帳號管理規則、憑證保護原則、有後果的動作一律留人工確認

## 這是給誰用的

- **一人公司老闆／小團隊創辦人**：需要 AI 幫忙管理行程、郵件、文件
- **忙碌的專業人士**：想減少行政瑣事、把時間留給真正需要判斷的事
- **AI 技術愛好者**：想打造一個真的懂你工作習慣的專屬 AI 助理，不只是聊天

## 怎麼安裝

```bash
git clone https://github.com/AIJobpublic/aijob-ai-boss-assistant.git
ln -s "$PWD/aijob-ai-boss-assistant" ~/.claude/skills/aijob-ai-boss-assistant
```

裝好之後，跟 Claude 說「幫我訓練一個AI老闆助理」或「我要一個能管理行程郵件的AI助理」這類問法就會自動觸發，帶你依序讀完人設、溝通風格、任務交付流程與行為規則四份模板。

## 常見問題

**裝上去 AI 就馬上懂我的工作習慣嗎？**
不會。這是模板，不是成品——訓練完之後需要你實際用一段時間，把它做錯的地方寫進規則檔修正，才會真的變成「懂你」的助理。不要期待裝上去就完美運作。

**一定要用 OpenClaw 框架嗎？**
原始模板是基於 OpenClaw 設計的，但核心是文字模板（人設、規則、流程），其他能讀取長文件當系統提示詞的 AI Agent 框架理論上也適用，只是沒有實測過。

**會不會不小心把我的真實帳號密碼寫進去？**
模板本身只有規則跟流程，不涉及任何真實憑證。`references/security.md` 有完整的憑證保護原則，串接 Google 帳號前建議先讀過。

## 授權

MIT License，自由使用、修改、散布。

## 覺得有幫助？

給個 ⭐ 是最簡單的支持方式。如果你想要一套更完整、幫你把整個工作流程自動化的 AI 系統，不只是助理人設，這正是 [AIJOB](https://aijob.com.tw) 在做的事——[免費技術診斷](https://lin.ee/ZTgJbYG)。
