System owners often need to log in to their Powerwall Gateway as part of their troubleshooting steps. This gateway portal is available on PW, PW2 and PW+ systems. PW3 systems do not have this portal and will need to use the Tesla or Tesla Pros app.

## Step 1 - IP address

To locate the IP address of your Powerwall gateway on your network you can use the pypowerwall command line tool:

```bash
# Install python library
pip install pypowerwall

# Scan for Powerwalls
python3 -m pypowerwall scan
```

```
pyPowerwall Network Scanner [0.1.2]
Scan local network for Tesla Powerwall Gateways

    Your network appears to be: 10.0.1.0/24

    Enter Network or press enter to use 10.0.1.0/24: 

    Running Scan...
      Host: 10.0.1.16 ... OPEN - Not a Powerwall
      Host: 10.0.1.26 ... OPEN - Not a Powerwall
      Host: 10.0.1.36 ... OPEN - Found Powerwall 1232100-00-E--TG123456789ABG
      Done                           

Discovered 1 Powerwall Gateway
     10.0.1.36 [1232100-00-E--TG123456789ABG]
```

## Step 2 - Browser

Using your browser, go to the IP address identified in Step 1. On most systems, you will be presented with a security warning simliar to this one from Safari:

<img width="704" alt="image" src="https://github.com/user-attachments/assets/e4dd3d0b-602d-4030-a563-c6139aa881ef" />

You will need to click "visit this website" (or similar) link to continue.

## Step 3 - Dismiss Upgrade Screens

The Powerwall gateway portal now advises you (the installer) to user the Tesla One mobile app instead. You will need to bypass this to get to the login page. There are TWO screens, click the "Continue" and "Upgrade Later" buttons:

<img width="895" alt="image" src="https://github.com/user-attachments/assets/ef095081-a612-4b6e-b8bf-a35f5d6e5da9" />


## Step 4 - Login

Use the customer login-type. You will now use your email address and Tesla password to log in:

<img width="531" alt="image" src="https://github.com/user-attachments/assets/cc89e6fa-ead5-4cb6-9eaf-0401c7915fa5" />

If the password doesn't work, try using the last 5 characters of the password written on the Powerwall Gateway (often on a QR code).

## Step 5 - The Portal

Once you have successfully logged in, you should see the power flow animation and customer menu:

<img width="866" alt="image" src="https://github.com/user-attachments/assets/69a4f98a-711c-4462-8f55-99fd6191b7b4" />


