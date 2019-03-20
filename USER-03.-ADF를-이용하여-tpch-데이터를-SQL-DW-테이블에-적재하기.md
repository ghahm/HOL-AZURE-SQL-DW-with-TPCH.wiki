### (1) 포탈에서 Azure Data Factory 생성하기
* [Azure Data Factory UI를 사용하여 데이터 팩터리 만들기](https://docs.microsoft.com/ko-kr/azure/data-factory/quickstart-create-data-factory-portal)
* [데이터 복사 도구를 사용하여 데이터 복사](https://docs.microsoft.com/ko-kr/azure/data-factory/quickstart-create-data-factory-copy-data-tool)

### (2) ADF 시작하기 - 데이터 복사 도구 (Azure Blob -> SQL DB)
* [데이터 복사 도구를 사용하여 Azure Blob Storage에서 SQL 데이터베이스로 데이터 복사](https://docs.microsoft.com/ko-kr/azure/data-factory/tutorial-copy-data-tool)

### (3) ADF의 Authoring Tool을 이용하여 tpch 데이터를 SQL DW 테이블에 적재하기
1. Connections에서 Azure Blob과 Azure SQL DW를 Linked Services로 설정하기
2. Datasets에서 Source Dataset인 Blob의 각 파일(총 8개 파일)을 Datasets로 설정하기
3. Datasets에서 Destination Dataset인 SQL DW의 각 테이블(8개 테이블)을 Datasets로 설정하기
4. Pipelines서 8개의 Copy Pipeline 및 Activity를 설정하고 실행하여 복사

**_(추가) SQL DW 성능을 고려하여 Polybase 적용 테스트 (10G 짜리로??)_**
