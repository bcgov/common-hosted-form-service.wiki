[Home](.) > [CHEFS Capabilities](CHEFS-Capabilities) > [Data Management](Data-Management) > **Generating API keys**
***


Connect your 3rd party applications with CHEFS to give it access to any of your form's data through our [documented CHEFS API specifications](https://submit.digital.gov.bc.ca/app/api/v1/docs).

**On this page:**
* [How to generate and regenerate an API key](Generating-API-Keys#how-to-generate-and-regenerate-an-api-key)
* [How to make a call to the CHEFS API](Generating-API-Keys#how-to-make-a-call-to-the-chefs-api)


## How to generate and regenerate an API key

You can generate an API key by going to your "Form Settings" and opening the `API Key` Panel. If you want to generate a new API key, click the `Generate API Key` button below and confirm your selection.

![HTML Tag: div, CSS Class: alert alert-primary](images/generate_key.png)

Once you have generated your key, you can click on the `Show Secret` icon to view and use this key in your applications to make calls to our [endpoints](https://chefs.nrs.gov.bc.ca/app/api/v1/docs).

Please note to never keep your API keys in an unsecure area.

Once you have an API Key, the `Regenerate API Key` button will invalidate the old key and create a new key. The old key will no longer work to access the API, and you will have to update your applications to use the new key.

## How to make a call to the CHEFS API
**[Back to top](#top)**

You can make calls to our [endpoints](https://submit.digital.gov.bc.ca/app/api/v1/docs) by using [Basic Authorization](https://datatracker.ietf.org/doc/html/rfc7617#section-2).

>If you require more information about how to use Basic Authorization, follow this link: https://datatracker.ietf.org/doc/html/rfc7617#section-2

1. Your Username corresponds to your `Form's ID`

You can find your Form's ID by going to your Form Settings page, and copying it from the URL

![HTML Tag: div, CSS Class: alert alert-primary](images/form_id_url.png)

2. Your Password corresponds to your `Generated API Key`

## Note

You can only make requests to the endpoints that have a BasicAuth Authorization type from our [API Specifications](https://submit.digital.gov.bc.ca/app/api/v1/docs).

![HTML Tag: div, CSS Class: alert alert-primary](images/api_spec_basic_auth.png)

**[Back to top](#top)**
