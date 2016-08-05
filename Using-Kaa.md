# Using Kaa

**Please note!** On this guide, I will not go through every single component on Kaa's Administrator UI. For a more comprehensive guide, please refer to [Administrator UI guide](http://docs.kaaproject.org/display/KAA/Administration+UI+guide) on Kaa's documentation.

Also, note that all these actions can be done with REST API calls. For information on Kaa's REST API, please refer to [Admin REST API](http://docs.kaaproject.org/display/KAA/Admin+REST+API) on Kaa's documentation.

## Kaa admin

After you've succesfully installed Kaa you can access the admin UI via [http://your-ip:8080/kaaAdmin](http://your-ip:8080/kaaAdmin). When you visit that address for the first time you will be instructed to create an admin user for Kaa, this user functions basically as a root user. So input your desired, but secure, username and password and login.

![First login](https://raw.githubusercontent.com/IoTitude/IOTCity/master/kaa_first_login.png)

Next, you should configure your outgoing email settings to you can create tenant users and developer users. Click settings on top right corner and select **Outgoing email settings**. Here fill the fields according to your SMTP server configuration. You can use Google's STMP for Gmail if you don't have your own SMTP server, in which case the settings would be accordingly:

* SMTP Protocol: SMTPS
* SMTP Host: smpt.gmail.com
* SMPT Port: 465
* Username and password are your Gmail username and password

![Outgoing email settings](https://raw.githubusercontent.com/IoTitude/IOTCity/master/kaa_outgoing_email.png)

Now you should be good to go and create your first tenant. Click on **Tenants** and then **Add tenant**. Here input tenant name, username and email as you desire. A temporary password and the username will be sent to the tenant email address. You will be prompted to change the temporary password when first time logging in as the newly created tenant user.

![Create tenant](https://github.com/IoTitude/IOTCity/blob/master/kaa_create_tenant.png)

## Tenant admin

Tenant user has a little more actions than Kaa admin user. Tenant user can create applications, developer users and event class families.

Let's create an application first, as it is really straightforward. Just select **Applications** and **Add application**. Here you fill in the desired name for your application and credentials service. If you don't know which option to choose from, select **Trustful**. The differences between the two choices are

* Trustful: Any endpoint can register and connect to Kaa cluster
* Internal: Only specified endpoints can register and connect to Kaa cluster

![Create application](https://raw.githubusercontent.com/IoTitude/IOTCity/master/kaa_create_application.png)

So basically with **Internal** credentials you need to register desired endpoints separately. Click **Add** after you've filled in all the fields. Then we should create a developer user who makes the actual development for your applications. Select **Users** and **Add user**. Fill in the fields and from **Account role** dropdown be sure to select **Tenant developer**. Again, a temporary password will be sent to the specified email address and a password change will be prompted upon login.

![Create developer](https://raw.githubusercontent.com/IoTitude/IOTCity/master/kaa_create_developer.png)

For **Event class families**, and events overall, I've written a separate guide. If you plan on using events in your application, please see the guide [here](https://github.com/IoTitude/IOTCity/wiki/Kaa-events).

Login to your developer user and expand **Applications** and your application on the left side menu. Here you see your application's title and application token. Application token is mostly used with REST API.

![Application details](https://raw.githubusercontent.com/IoTitude/IOTCity/master/kaa_application_details.png)

First, let's create the schemas we need for our test application. Expand **Schemas** and then select **Notification**. Notifications are messages that can be sent via Kaa server. No data can be exchanged between applications, however, so notifications are best used when, for example, notifying users of possible maintenance. Press the **Add schema** button and input your desired name for the schema. Then on the **Schema** legend input the name and namespace for your notification. You also need to add at least one field to your notification, and on this example, I'm going to add a single string with plain text and maximum length of 100 characters.

![Notification schema](https://raw.githubusercontent.com/IoTitude/IOTCity/master/kaa_notification_schema.png)

Next, we will create a log schema. On your installation, you should have Cassandra or MongoDB ready and working. Log schema tells Kaa what kind of data to send to Cassandra/MongoDB. So go ahead and click **Log** under **Schemas** menu and click **Add Schema**. Again, input your desired name for your log schema and then the name and namespace for your log. You need to add at least one field in your log, and on this example, I'm going to add a single string named message.

![Log schema](https://raw.githubusercontent.com/IoTitude/IOTCity/master/kaa_log_schema.png)

Now we have our schemas up and ready to roll. Next, we will create a notification topic for your application. Notification topic is used to send notifications to endpoints. Click **Notification topics** on menu and then click **Add notification topic**. Here you only need to input the name for your notification topic. You can also make your notification topic non-mandatory, meaning that your endpoints need to manually subscribe to that notification topic. I'm going to make my topic mandatory, but you can choose however you like.

![Notification topic](https://raw.githubusercontent.com/IoTitude/IOTCity/master/kaa_notification_topic.png)

We also need to add our notification topic to our endpoint group. Select **Endpoint groups** and then the only item in the list. Scroll down and you should see a button that has **Add notification topic** in it. Click the button, select your notification topic and then click **Add**.

![Add notification topic](https://raw.githubusercontent.com/IoTitude/IOTCity/master/kaa_add_notification_topic.png)

Then we should create a log appender. Log appender tells Kaa where our Cassandra/MongoDB installation is, that is the keyspace and table for our application and how the data should be inserted. Select **Log appenders** and click **Add log appender** button. Insert the name, schema versions and type. I've noticed that setting minimum and maximum schema version to the same version is the best way to go. On **Log metadata** select **Timestamp** and **Endpoint key hash**, just to get some extra data inserted. On this example, I'll be using Cassandra, and unfortunately, I don't have any experience with MongoDB so if you're using MongoDB instead of Cassandra the next couple parts aren't so helpful for you.

![Log appender](https://raw.githubusercontent.com/IoTitude/IOTCity/master/kaa_log_appender1.png)

Input your Cassandra host address and port. Cassandra's default port is 9042, so don't change that unless you have configured your Cassandra installation differently. You also need to configure authentication credentials if you have configured your Cassandra to require authentication.

![Log appender](https://raw.githubusercontent.com/IoTitude/IOTCity/master/kaa_log_appender2.png)

Next we will configure our keyspace and table settings. You should have a keyspace named Kaa in your Cassandra, so let's use that. Table name can be anything you want and it's also possible to use variables like **$app_token** in the name. For column mapping we need two header fields with values **applicationToken** and **timestamp**, as we selected these on **Log metadata**. We will also add our message as one column. No clustering will be used here.

![Log appender](https://raw.githubusercontent.com/IoTitude/IOTCity/master/kaa_log_appender3.png)

We are almost ready to start writing our application. Next we need to create a user verifier, as events in Kaa require user verifier to work. Select **User verifiers** and click **Add user verifier**. We will be using **Trustful verifier** here, but it's also possible to create Twitter, Facebook and Google+ verifiers if you have the needed credentials and tokens for those.

![User verifier](https://raw.githubusercontent.com/IoTitude/IOTCity/master/kaa_user_verifier.png)

Now we are ready to create and generate an SDK package. SDK package contains all your schemas, log appender configurations and other configurations that your application needs. Select **SDK profiles** and click **Add SDK profile**. Input the name and select desired schema versions. Expand **Event class families** and select your event class family mapping from the list. Remember to select your user verifier as on **Default user verifier**, too. Click **Add** and you're good to go.

![Create SDK profile](https://raw.githubusercontent.com/IoTitude/IOTCity/master/kaa_sdk_profile_creation.png)

Now you're able to generate your SDK package. Kaa supports Java, C, C++, Objective-C and Android platforms, so select which ever suits your needs the best. All of them will contain the same things and Kaa will create the whole package automatically for you. I'm personally going to generate my SDK for Java, and the small application example will be written in Java.

To continue with this tutorial, please read my guide on creating your [first Kaa application](https://github.com/IoTitude/IOTCity/wiki/First-Kaa-application).