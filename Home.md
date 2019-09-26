Welcome to the PayPalPaymentGateWay wiki!

# Fetch Token Info Using Below COde:

` new TokenInfo(context,PayPAL_CLIENT_ID,PayPal_Secret_ID,"authorization_code",this).execute();`

**NOTE** Implement `TokenInfo.OnTokenInfoListener` in your activity or Fragment.

at the end in Response You Will Get: Access Token.

`@Override
    public void onTokenInfo(TokenBean tokenBean) {
        
        String accessToken=tokenBean.getAccessToken();

    }`
# Fetch CUrrent Payment Detail Using Payment id. for that Type Below COde.

new PaymentInfo(context,payPalPaymentID,accessToken,this).execute();

Here Implement `PaymentInfo.OnPaymentInfoListener` helps you to fetch all details of current payment.
