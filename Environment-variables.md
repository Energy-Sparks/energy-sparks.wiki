# Environment Variables

For development, you might need some environment variable setting locally. The main ones are outlined here:

The `.env` file in the `energy-sparks` directory contains environment variables used to config the application. It is never added to source control. To run the basic application, no variables are required. For some functionality though, you will want to set the relevant variables

### Database

```
DEV_DB_HOST=localhost
DEV_DB_NAME=energy_sparks_development
DEV_DB_USERNAME=postgres
DEV_DB_PASSWORD=...
```

### AWS environment variables

To access the AWS S3 buckets, either for downloading data or for using ActiveStorage, the following variables need to be set

```
### Required for importing data
AWS_S3_AMR_DATA_FEEDS_BUCKET=

### AWS SDK picks these up for authentication
### As does storage.yml
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_DEFAULT_REGION=

### Default bucket
### Referenced in storage.yml
AWS_S3_ACTIVE_STORAGE_BUCKE=
```

### Third party service variables

```
### Essential to do the twilio SMS sending
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=

### Required for Mailchimp forms only
MAILCHIMP_API_KEY=
MAILCHIMP_ENDPOINT=

### Training page
EVENTBRITE_ORG_ID=
EVENTBRITE_API_TOKEN=

GOOGLE_ANALYTICS_CODE="UA-XXXX-Y"

## Transifex
TRANSIFEX_API_KEY=
TRANSIFEX_PROJECT=
TRANSIFEX_DELETABLE_PROJECTS=
```

Check the code for other variables.