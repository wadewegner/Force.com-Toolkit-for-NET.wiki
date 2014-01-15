The Web Server OAuth Flow is used by applications that are hosted on a secure server and protect the secrets of the Connected App, which is an application that integrates with the Force.com APIs. This sample application demonstrates how to use the Web Server OAuth Flow to retrieve an Access Token that you can use to call into the Force.com APIs.

## How do I create a Connected App?

Follow these steps to create a **Connected App**:

- From **Setup**, click **Create** | **Apps**.
- In the Connected Apps section, click **New**.
- Select **Enable OAuth Settings** to configure authentication settings.
- Enter the **Callback URL** (endpoint) that Salesforce calls back to your application during OAuth. To run this sample live use **https://sfdcauth.cloudapp.net/api/callback**.
- Add all supported OAuth scopes to **Selected OAuth Scopes**. These scopes refer to permissions given by the user running the connected app, and are followed by their OAuth token name in parentheses:

## How do I get my Consumer Key?

Once you have created your [Connected App](https://github.com/developerforce/Force.com-Toolkit-for-NET/wiki/Web-Server-OAuth-Flow-Sample#how-do-i-create-a-connected-app) the system will automatically create a **Consumer Key**. 

- From **Setup**, click **Create** | **Apps**.
- Select the **Connected App** you recently created.
- Under the **API (Enable OAuth Settings)** you can copy the **Consumer Key** that was generated for your **Connected App**.

## How do I get my Consumer Secret?

Once you have created your [Connected App](https://github.com/developerforce/Force.com-Toolkit-for-NET/wiki/Web-Server-OAuth-Flow-Sample#how-do-i-create-a-connected-app) the system will automatically create a **Consumer Secret**. 

- From **Setup**, click **Create** | **Apps**.
- Select the **Connected App** you recently created.
- Under the **API (Enable OAuth Settings)** click the **Click to reveal** link to show your **Consumer Secret**.
- Once revealed you can copy the **Consumer Secret** that was generated for your **Connected App**.

## Am I using the Test Environment?

Enterprise, Unlimited, and Performance Edition customers have access to the Salesforce Sandbox, which is a testing environment that offers a full or partial copy of your organization's live production data. When using the test environment you will interact with the test authorization endpoint, found at https://test.salesforce.com/services/oauth2/authorize. If you are using one of these environments, then click the checkbox.

It's likely, however, that you're using a [Developer Edition Environment](http://wiki.developerforce.com/page/Developer_Edition) which uses the following authorization endpoint: https://login.salesforce.com/services/oauth2/authorize.

For more information, see the article [Using a Developer or Sandbox Organization](http://www.salesforce.com/us/developer/docs/apexcode/Content/apex_intro_get_dev_account.htm).