# 安全说明

## 邮箱凭据

`my_mail.py` 通过本地 `my_p.py` 读取邮箱密码或 SMTP 授权码：

```python
password = my_p.password
```

`my_p.py` 已在 `.gitignore` 中忽略。请：

- 将 `my_p.example.py` 复制为 `my_p.py` 后再填写凭据；
- 使用专用邮箱和 SMTP 授权码，不要使用主邮箱登录密码；
- 不要把 `my_p.py`、Cookie、邮箱密码、授权码或验证码提交到 Git 或发给他人；
- 如果凭据曾经进入提交历史，应立即修改密码/撤销授权码，并考虑使用 `git filter-repo` 清理历史后通知协作者重新克隆。仅删除当前文件中的凭据不能撤销已经公开的泄露。

## 历史记录

本项目早期提交中曾包含明文邮箱密码。即使当前版本已经改为读取 `my_p.py`，旧提交仍然可以被查看；使用该邮箱的用户应立即轮换凭据。

## 报告问题

如果发现新的安全问题，请优先通过 GitHub Security Advisories 私下报告；不要在公开 issue 中粘贴真实凭据。
