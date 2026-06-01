---
name: paperclip-zh-cn
description: 将 Paperclip UI 界面完整汉化为简体中文。扫描所有前端组件，替换硬编码英文为中文，添加 zh-CN 语言包，创建语言切换器。
---

# Paperclip 中文汉化技能

> 将 Paperclip 的 React UI 完整汉化为简体中文。
> 适用于已部署的 Paperclip 实例。

---

## 0. 前置检查

开始前确认：
1. 项目根目录有 `ui/src/` 目录
2. 项目使用 React + i18next（Paperclip 默认配置）
3. 备份原始文件

**第一步输出：** "确认 Paperclip 项目结构，开始汉化。"

---

## 1. 创建 zh-CN 语言包

在 `ui/src/i18n/locales/zh-CN.json` 创建中文语言文件：

```json
{
  "app": {
    "noCompanies": {
      "title": "创建您的第一家公司",
      "description": "从创建公司开始。",
      "newCompany": "新建公司"
    }
  }
}
```

> Paperclip 使用 `import.meta.glob("./locales/*.json")` 自动加载，文件存在即生效。

---

## 2. 替换组件中的硬编码字符串

扫描 `ui/src/components/` 下所有 `.tsx` 文件，执行以下替换：

### 导航和通用 UI
| 英文 | 中文 |
|------|------|
| `"Dashboard"` | `"控制台"` |
| `"Settings"` | `"设置"` |
| `"Agents"` | `"智能体"` |
| `"Agent"` | `"智能体"` |
| `"Tasks"` | `"任务"` |
| `"Task"` | `"任务"` |
| `"Issues"` | `"工单"` |
| `"Issue"` | `"工单"` |
| `"Companies"` | `"公司"` |
| `"Company"` | `"公司"` |
| `"Budget"` / `"Budgets"` | `"预算"` |
| `"Employees"` / `"Employee"` | `"成员"` |
| `"Goals"` / `"Goal"` | `"目标"` |
| `"Reports"` / `"Report"` | `"报告"` |
| `"Heartbeat"` / `"Heartbeats"` | `"心跳"` |
| `"Schedule"` | `"调度"` |

### 操作按钮
| 英文 | 中文 |
|------|------|
| `"Create"` | `"创建"` |
| `"Save"` | `"保存"` |
| `"Cancel"` | `"取消"` |
| `"Delete"` | `"删除"` |
| `"Edit"` | `"编辑"` |
| `"Submit"` | `"提交"` |
| `"Close"` | `"关闭"` |
| `"Back"` | `"返回"` |
| `"Next"` | `"下一步"` |
| `"Confirm"` | `"确认"` |
| `"Search"` | `"搜索"` |
| `"Filter"` | `"筛选"` |
| `"Refresh"` | `"刷新"` |
| `"Send"` | `"发送"` |

### 状态
| 英文 | 中文 |
|------|------|
| `"Loading..."` / `"Loading"` | `"加载中..."` |
| `"Active"` | `"运行中"` |
| `"Inactive"` | `"已停止"` |
| `"Running"` | `"运行中"` |
| `"Paused"` | `"已暂停"` |
| `"Completed"` | `"已完成"` |
| `"Failed"` | `"失败"` |
| `"Pending"` | `"等待中"` |
| `"Queued"` | `"排队中"` |
| `"Error"` | `"错误"` |
| `"Success"` | `"成功"` |
| `"Warning"` | `"警告"` |

### 对话和消息
| 英文 | 中文 |
|------|------|
| `"Chat"` | `"对话"` |
| `"Conversation"` | `"会话"` |
| `"Message"` / `"Messages"` | `"消息"` |

### 常见句子
| 英文 | 中文 |
|------|------|
| `"No recent agent runs."` | `"暂无最近的智能体运行。"` |
| `"No agents found."` | `"未找到智能体。"` |
| `"No tasks found."` | `"未找到任务。"` |
| `"No issues found."` | `"未找到工单。"` |
| `"View all"` | `"查看全部"` |
| `"View more"` | `"查看更多"` |
| `"Show more"` | `"显示更多"` |
| `"Show less"` | `"收起"` |
| `"Learn more"` | `"了解更多"` |
| `"Get started"` | `"开始使用"` |
| `"Sign in"` | `"登录"` |
| `"Sign out"` / `"Log out"` | `"退出登录"` |

### 费用相关
| 英文 | 中文 |
|------|------|
| `"Cost"` / `"Costs"` | `"费用"` |
| `"Tokens"` | `"Token"` |
| `"Usage"` | `"用量"` |

### 看板状态
| 英文 | 中文 |
|------|------|
| `"To Do"` | `"待办"` |
| `"In Progress"` | `"进行中"` |
| `"Done"` | `"完成"` |

---

## 3. 替换规则

1. **精确匹配**：只替换独立的字符串字面量，不破坏变量名或 API 字段
2. **保留引号风格**：双引号替换为双引号，单引号替换为单引号
3. **跳过注释和代码**：不替换注释中的英文，不替换函数名、变量名
4. **大小写敏感**：`"dashboard"` 和 `"Dashboard"` 分别处理

---

## 4. 创建语言切换器

在 `ui/src/components/` 创建 `LanguageSwitcher.tsx`：

```tsx
import { useTranslation } from "react-i18next";
import { i18n } from "../i18n";

const languages = [
  { code: "en", label: "English" },
  { code: "zh-CN", label: "中文" },
];

export function LanguageSwitcher() {
  const { i18n: i18nInstance } = useTranslation();

  return (
    <select
      value={i18nInstance.language}
      onChange={(e) => i18n.changeLanguage(e.target.value)}
      className="rounded border bg-background px-2 py-1 text-sm"
      aria-label="Language"
    >
      {languages.map((lang) => (
        <option key={lang.code} value={lang.code}>
          {lang.label}
        </option>
      ))}
    </select>
  );
}
```

然后在顶部导航栏或设置页面中引入此组件。

---

## 5. 完成检查

汉化完成后：
1. 运行 `pnpm build` 确认无编译错误
2. 检查是否有遗漏的英文字符串
3. 确认语言切换器可正常工作

**最终输出：** "汉化完成。已替换 XX 个字符串，添加 zh-CN 语言包，创建语言切换器。"

---

## 注意事项

- 此技能仅修改 UI 显示文字，不改变 API 字段名或数据库结构
- 如需回滚，从备份目录恢复即可
- Paperclip 更新后可能需要重新运行此技能
