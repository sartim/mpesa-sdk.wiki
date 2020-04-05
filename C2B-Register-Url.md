_C2B Register Url_

    from mpesa_sdk.gateway import Mpesa

    access_token = oauth_generate_token(
        consumer_key="Consumer Key", 
        consumer_secret="Consumer Secret", 
        grant_type="client_credentials", 
        env="sandbox"
    )
    mpesa = Mpesa(access_token)
    data = {
        "ShortCode": " " ,
        "ResponseType": " ",
        "ConfirmationURL": " ",
        "ValidationURL": " "
    }
    mpesa.c2b_register_url(data)



    








