__Transaction Status__
    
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
        "CommandID": "TransactionStatusQuery",
        "TransactionID": "",
        "PartyA": "",
        "IdentifierType": "1",
        "ResultURL": "",
        "QueueTimeOutURL": "",
        "Remarks": " ",
        "Occasion": " "
    }
    mpesa.transation_status_request(data)