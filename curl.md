OAuth Post that retrieves a token
> tokenJson=$(curl -k -X POST -H "Accept: application/json" -d "${POST_BODY}" https://${CLIENT_ID}:${CLIENT_SECRET}@${SSO_SERVER}/oauth/token)

skip nscd (name server cache) - forces a get from the name server, not cache
> curl -v --resolve \<hostname\>:\<port\>$(host \<hostname\> \<nameserver\> | awk '/has address/ { print $4; exit }') https://\<hostname\>

