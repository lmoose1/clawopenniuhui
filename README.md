# 🦅 ClawOpenNiuhui - OpenClaw 配置备份

这是 OpenClaw AI 助手的配置备份仓库。

## 📁 内容

### 核心配置
- `AGENTS.md` - 代理工作流程
- `SOUL.md` - AI 行为准则
- `TOOLS.md` - 工具配置
- `USER.md` - 用户信息
- `IDENTITY.md` - AI 身份
- `HEARTBEAT.md` - 心跳检查
- `env.sh` - 环境变量

### 技能配置
- `skills/` - 已安装的技能

## 🚀 使用

1. 克隆仓库：
   ```bash
   git clone https://github.com/lmoose1/clawopenniuhui.git
   ```

2. 恢复配置：
   ```bash
   # 手动复制文件到 ~/.openclaw/workspace/
   ```

3. 添加 API Token：
   ```bash
   # 编辑 env.sh 添加实际的 Token
   nano env.sh
   ```

## 📊 信息
- **备份时间**: $(date)
- **GitHub 用户**: lmoose1
- **技能数量**: $(ls skills/ 2>/dev/null | wc -l)

## 🔧 技能列表
$(cd skills 2>/dev/null && for d in */; do echo "- ${d%/}"; done || echo "无技能")
