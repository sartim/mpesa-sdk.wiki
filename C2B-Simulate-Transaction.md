__C2B Simulate Transaction__
    
    from mpesa_sdk.gateway import Mpesa

    access_token = oauth_generate_token(
        consumer_key="Consumer Key", 
        consumer_secret="Consumer Secret", 
        grant_type="client_credentials", 
        env="sandbox"
    )
    mpesa = Mpesa(access_token)
    data = {
        "ShortCode": "",
        "CommandID": "CustomerPayBillOnline",
        "Amount": "",
        "Msisdn": "",
        "BillRefNumber": ""
    }
    mpesa.c2b_simulate_transaction(data)