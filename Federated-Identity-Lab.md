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

### Use the [Flask Web App Code](https://requests-oauthlib.readthedocs.io/en/latest/examples/real_world_example.html#real-example) for the following:
* Have it “import json”
* Have it read in creds.json
* Change variables to use values from json file
* Change last block to use SSL

### Once that is done create and source the environment
```
python3 -m venv venv
source venv/bin/activate
```
* You will also need to install other requirements
```
pip3 install wheel
pip3 install Flask
pip install Flask-Session
pip3 install pyOpenSSL
pip3 install requests_oauthlib
```
* Then run webapp.py
```
python3 webapp.py
```

## Start the webapp
![image](https://github.com/Duncanqwe/SEC440/assets/70866959/e517f934-5fea-4837-b1b1-6a597ee8bb7a)

## Successful connection
![image](https://github.com/Duncanqwe/SEC440/assets/70866959/268133a7-cad4-4872-974e-a514890769fb)

## Profile after authentication
![image](https://github.com/Duncanqwe/SEC440/assets/70866959/ac778eea-d9e3-46d9-983c-e51bbd315971)

# Setting up Prod OAuth
![image](https://github.com/Duncanqwe/SEC440/assets/70866959/c9230fda-b882-4f38-898f-c2065fab4156)
![image](https://github.com/Duncanqwe/SEC440/assets/70866959/f2c1d878-cd84-4a78-92ff-a3a2872f59c7)

### New OAuth
![image](https://github.com/Duncanqwe/SEC440/assets/70866959/d39fc4a2-f610-4234-9e9e-a637d1353ee1)

* If you used a new box do the following to set up SSH
```
chmod 400 Ethan_Prep_Keypair.pem
ssh -i Ethan_Prep_Keypair.pem ubuntu@ec2-52-201-212-145.compute-1.amazonaws.com
```

```
python3 -m venv venv
source venv/bin/activate
pip install wheel Flask pyOpenSSL requests-oauthlib
pip install requests-oauthlib
python3 awswebapp.py
```