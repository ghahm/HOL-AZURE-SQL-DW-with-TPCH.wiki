# [강사용] 수강생들의 Blob 계정에 데이터 복사하기
### (이후 단계에서 Azure Data Factory를 이용하여 Azure SQL DW에 TCPH 데이터를 로딩하기 위하여)


\# if necessary, change your own resource name <br>
Connect-AzAccount

Select-AzureRmSubscription -SubscriptionName "[My SubscriptionName]" # (ex)"Azure Hands On Lab"

$location = "Korea Central"

\# Source Storage Account context <br>
$src_storageAccount = Get-AzureRmStorageAccount -ResourceGroupName "AHOL-INST-01-GRP" -AccountName "inst01blob" <br>
$src_ctx = $src_storageAccount.Context

\# 20 users <br>
\# des_resourceGroup = "AHOL-USER-01-GRP" ~ "AHOL-USER-20-GRP" <br>
\# storageaccountName  = "user01blob" ~ "user20blob" <br>
$start_seq = 1 <br>
$end_seq = 20

$containerName = "testdata"

\# 다른 Blob으로 복사하기 (단, Blob과 Container는 생성되어 있어야 함) <br>
For ($seq=$start_seq; $seq -le $end_seq; $seq++) {
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if ($seq -le 9)
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$des_resourceGroup = "AHOL-USER-0" + $seq + "-GRP"
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$storageaccountName = "user0" + $seq + "blob"
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;} else
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$des_resourceGroup = "AHOL-USER-" + $seq + "-GRP"
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$storageaccountName = "user" + $seq + "blob"
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$des_storageAccount = Get-AzureRmStorageAccount -ResourceGroupName <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$des_resourceGroup -AccountName $storageaccountName
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$des_ctx = $des_storageAccount.Context<br>
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Get-AzureStorageBlob -Container $containerName -Blob "tpch/org/1G/*" -Context $src_ctx | Start-AzureStorageBlobCopy -DestContext $des_ctx -DestContainer $containerName -Force
<br>}

