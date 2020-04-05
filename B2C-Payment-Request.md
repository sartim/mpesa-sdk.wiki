__B2C Payment Request__
  
    from mpesa_sdk.gateway import Mpesa

    access_token = oauth_generate_token(
        consumer_key="Consumer Key", 
        consumer_secret="Consumer Secret", 
        grant_type="client_credentials", 
        env="sandbox"
    )
    mpesa = Mpesa(access_token)
    data = {
        "InitiatorName": "",
        "SecurityCredential": "",
        "CommandID": "",
        "Amount": "",
        "PartyA": "",
        "PartyB": "",
        "Remarks": "",
        "QueueTimeOutURL": "" ,
        "ResultURL": "",
        "Occassion":  ""
    }
    mpesa.b2c_payment_request(data)