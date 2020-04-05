__Account Balance__
    
    from mpesa_sdk.gateway import Mpesa

    access_token = oauth_generate_token(
        consumer_key="Consumer Key", 
        consumer_secret="Consumer Secret", 
        grant_type="client_credentials", 
        env="sandbox"
    )
    mpesa = Mpesa(access_token)
    data = {
        "Initiator": "",
        "SecurityCredential": "",
        "CommandID": "AccountBalance",
        "PartyA": "",
        "IdentifierType": "4",
        "Remarks": "",
        "QueueTimeOutURL": "",
        "ResultURL": ""
    }
    mpesa.account_balance_request(data)