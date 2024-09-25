Welcome to the windows-utils wiki!

Install Microsoft Edge Browser for Enterprise
```powershell
Invoke-WebRequest -Uri https://bit.ly/3XqIMyq -OutFile MicrosoftEdgeEnterpriseX64.msi -UseBasicParsing
```

- Windows path character length limit 260. 
  - 用户可以通过在组策略中激活 `Enable NTFS long paths`，来突破260个字符的文件路径长度限制。
- 如何搜索组策略
  - 右键管理模板->启用筛选器
  - 再次右键管理模板->筛选器选项->启用关键词筛选器 这样就可以筛选出我们所需要的相关组策略了