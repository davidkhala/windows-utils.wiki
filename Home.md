Welcome to the windows-utils wiki!

Install Microsoft Edge Browser for Enterprise
```powershell
Invoke-WebRequest -Uri https://bit.ly/3XqIMyq -OutFile MicrosoftEdgeEnterpriseX64.msi -UseBasicParsing
```

- Windows path character length limit 260. 
  -  用户可以通过在组策略中激活 `Enable NTFS long paths`，来突破260个字符的文件路径长度限制。