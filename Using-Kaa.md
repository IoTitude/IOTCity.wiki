# Using Kaa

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

Login to your developer user and expand **Applications** and your application on the left side menu. Here you see a lot of different options, but don't worry. On the next parts of this guide we will go through all of them thoroughly.
