You may see the environment file and be shocked at first. But its easier than you might think. 

Let's take a look at our example environment file!
```env
#
# General Configuration
#
SOFTWARE_TITLE=Spacegame
SOFTWARE_INDEV=true
SOFTWARE_URI=https://example.com
SOFTWARE_TIMEZONE=Europe/Berlin
SOFTWARE_MIN_PASSWORD_LENGTH=8

#
# GAME_CONFIGURATION
#
GAME_EXTERNAL_CONTRACT_MINIMUM_LEVEL=50

#
# Database Configurations
#
DB_HOST=db
DB_NAME=db
DB_USER=db
DB_PASS=db

#
# Mailer
#
SMTP_HOST=localhost
SMTP_PORT=465
SMTP_USER=mail@example.com
SMTP_PASSWORD=password
SMTP_AUTH=true
SMTP_SSL=true

SMTP_DISPLAYNAME=Spacegame
SMTP_DISPLAYMAIL=mail@example.com
```

**SOFTWARE_TITLE**: Defines, how the Application should be named. Important for White-Label

**SOFTWARE_INDEV**: Can be true or false. Defines, if the Application runs in a Development Environment.

**SOFTWARE_URI**: Location, currently unused, but may be required later for White-Labeling

**SOFTWARE_TIMEZONE**: Required, to save the correct timestamp when something happened.

**SOFTWARE_MIN_PASSWORD_LENGTH**: Defines, what the minimum length for the password is

_To be continued_