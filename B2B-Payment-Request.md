__B2B Payment Request__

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
        "CommandID": "", 
        "SenderIdentifierType": "",
        "RecieverIdentifierType": "", 
        "Amount": "",
        "PartyA": "",
        "PartyB": "",
        "AccountReference": "",
        "Remarks": "",
        "QueueTimeOutURL": "",
        "ResultURL": ""
    }
    mpesa.b2b_payment_request(data)