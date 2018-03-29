입금  
————————————  
입금 메뉴 선택						selectMenu  
매체 입력							inputCard, inputBankbook, inputAccount  
계좌 정보 얻어옴						getAccount  
계좌가 유효한지 확인					validateAccount  
입금할 금액 입력						
입금할 금액 투입						insertMoney  
투입 금액 확인						confirmMoney  
수수료 계산							calculateCommission  
입금후 잔고(잔고+(입금금액-수수료)) 표시	  
비밀번호 입력						inputPassword  
비밀번호 확인						checkPassword  
입금								deposit  
명세표 출력							printReceipt  
매체 나옴							receiveCard, receivePassbook  


출금  
————————————  
출금 메뉴 선택						selectMenu  
매체 입력							inputCard, inputBankbook, inputAccount  
계좌 정보 얻어옴						getAccount  
계좌가 유효한지 확인					validateAccount  
출금할 금액 입력  						
수수료 계산							calculateCommission  
계좌 잔고 확인(수수료 포함)				checkAccountBalance  
출금후 잔고(잔고-(출금액+수수료)) 표시		
비밀번호 입력						inputPassword  
비밀번호 확인						checkPassword  
출금								withdraw  
현금받음							receiveMoney  
명세표 출력							printReceipt  
매체 나옴							receiveCard, receivePassbook  

송금  
—————————————  
송금 메뉴 선택						selectMenu  
매체 입력							inputCard, inputBankbook, inputAccount  
계좌 정보 얻어옴						getAccount  
계좌가 유효한지 확인					validateAccount  
송금할 계좌 입력						inputTransferAccount  
송금할 계좌 유효 확인					validateAccount  
송금할 금액 입력						inputSendMoney  
수수료 계산							calculateCommission  
계좌 잔고 확인(수수료 포함)				checkAccountBalance  
송금후 잔고(잔고-(송금금액+수수료)) 표시  
비밀번호 입력						inputPassword  
비밀번호 확인						checkPassword  
송금								transfer  
명세표 출력							printReceipt  
매체 나옴							receiveCard, receivePassbook  
  
거래 내역 확인   
——————————————    
거래 내역 확인 메뉴 선택				selectMenu  
매체 입력							inputCard, inputBankbook, inputAccount  
계좌 정보 얻어옴						getAccount  
계좌가 유효한지 확인					validateAccount  
비밀번호 입력						inputPassword  
비밀번호 확인						checkPassword  
거래 내역 출력						
명세표 출력							printReceipt  
매체 나옴							receiveCard, receivePassbook  