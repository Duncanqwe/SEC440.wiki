## Registering OAuth App under Setting > Dev Settings
![image](https://github.com/Duncanqwe/SEC440/assets/70866959/b863ec41-2a4b-4853-9c55-7234660bd9c8)
### *Make note of your client secret*
## Setting up Flask app on Ubuntu WAN

## WAN Box Setup
```
sudo apt update
sudo apt install python3-pip build-essential libffi-dev python3-dev python3-setuptools libssl-dev
sudo apt install python3.10-venv
```
### Install Virutalenwrapper
```
pip3 install virtualenvwrapper
```
### directory for OAuth and a creds jason file
```
mkdir oauthlab
cd oauthlab
sudo nano creds.json
```
### Cred.json content
```
{
    "client_id":"id",
    "client_secret":"secret",
    "authorization_base_url":"https://github.com/login/oauth/authorize",
    "token_url":"https://github.com/login/oauth/access_token"
}
```
> * Replace id with the client id from the oauth Test app
> * Replace secret with the client secret generated from the oauth Test app

![image](https://github.com/Duncanqwe/SEC440/assets/70866959/4f358573-aadd-43ce-80ce-0f5e952c5e89)



