```
  GNU nano 4.8                                                                                                  .env.local                                                                                                            # Note:- Replace localhost with '127.0.0.1' for Mac OSX
#        Linux and Windows will work fine with 'localhost'.

#        For running on some static IP, replace localhost with IP to use (Usually the network IP assigned to your device).

# General ------------------------
LOCAL=true
APP_ENV=development
DEPLOY_STAGE=local
RELEASE_NAME=
NOSSL=false
CERT=certs/cert.pem
KEY=certs/key.pem
# --------------------------------


# Client variables ---------------
APP_TITLE=Ethereal Engine
APP_LOGO=https://xrengine-static.s3-us-east-1.amazonaws.com/logo.png
APP_URL=https://localhost:3000
APP_HOST=localhost:3000
APP_PORT=3000

# Vite variables - Exposed to client side
VITE_FORCE_CLIENT_LOG_AGGREGATE=false
VITE_GA_TRACKING_ID=
VITE_SENTRY_DSN=
VITE_APP_HOST=localhost
VITE_APP_PORT=3000
VITE_FILE_SERVER=https://localhost:8642
VITE_SERVER_HOST=localhost
VITE_SERVER_PORT=3030
VITE_CORS_SERVER_PORT=3035
VITE_INSTANCESERVER_HOST=localhost
VITE_INSTANCESERVER_PORT=3031
VITE_FEATHERS_STORE_KEY=EtherealEngine-Auth-Store
VITE_EMAILJS_SERVICE_ID=
VITE_EMAILJS_TEMPLATE_ID=
VITE_EMAILJS_USER_ID=
VITE_ROOT_REDIRECT=false
VITE_READY_PLAYER_ME_URL=https://xre.readyplayer.me
VITE_ETH_MARKETPLACE=http://127.0.0.1:4000
# CHAPI Mediator URI
VITE_MEDIATOR_SERVER=https://authn.io
# Enable 'Login with Wallet'? (Disables other login methods)
VITE_LOGIN_WITH_WALLET=false
VITE_8TH_WALL=
# --------------------------------


# DB variables -------------------
MYSQL_USER=server
MYSQL_PASSWORD=password
MYSQL_DATABASE=xrengine
MYSQL_HOST=127.0.0.1
MYSQL_PORT=3306
MYSQL_URL=

MYSQL_TEST_USER=server
MYSQL_TEST_PASSWORD=password
MYSQL_TEST_DATABASE=xrengine
MYSQL_TEST_HOST=127.0.0.1
```