In this guide, I go through how to write your first Kaa application in Java. I will use the configurations from my [Using Kaa](https://github.com/IoTitude/IOTCity/wiki/Using-Kaa) guide. This guide includes:

* Basic Kaa client creation
* Notification sending
* Event sending between two applications
* Log sending to Cassandra

So let's start off by creating a new project. I'll name my project **FirstKaaApplication**, but feel free to use any name you want. Next, we need to add our SDK package to our project, so we can import different components later on. We also need libraries for SLF4J logger, and those can be downloaded from here.

Currently, our application looks like this:
```
package firstkaaapplication;

public class FirstKaaApplication {

    public static void main(String[] args) {
        // TODO code application logic here
    }
}
```
As I'm trying to keep this guide as simple as possible, let's create only one method. I'll name our method **runApplication**. Inside our method let's insert this code snippet:
```
KaaClient kaaClient = Kaa.newClient(new DesktopKaaPlatformContext(), new SimpleKaaClientStateListener() {
            @Override
            public void onStarted() {
                LOG.info("Kaa SDK client started!");
            }
        });
        kaaClient.start();
    }
```
This creates our Kaa client and overrides an abstract onStarted method and then starts the client. Kaa client is used to connect to Kaa server and do pretty much everything we want our application to be able to do.

Next, we want to add topic and notification listeners. These allow us to get updates on notification topics and to receive notifications. Insert into your method these code snippets:
```
kaaClient.addTopicListListener(new NotificationTopicListListener() {
            @Override
            public void onListUpdated(List<Topic> topicList) {
                for (Topic topic : topicList) {
                    LOG.info("Received topic with id {} and name {}", topic.getId(), topic.getName());
                }
            }
        });
        
        kaaClient.addNotificationListener(new NotificationListener() {
            @Override
            public void onNotification(long topicId, TestNotification notification) {
                LOG.info("Received notification {} for topic with id {}", notification, topicId);
            }
        });
```
Now, let's login to our developer user on Kaa Administrator UI. Select your application and **Notification topics** and click the envelope button on your topic. Here you can send a notification to your applications on that endpoint group which the topic is assigned to. When you've filled the notification body, press the **Send** button and you should see from your application's logs that you received the notification successfully.

![Send notification](https://raw.githubusercontent.com/IoTitude/IOTCity/master/kaa_send_notification.png)
```
INFO org.kaaproject.kaa.client.channel.impl.DefaultChannelManager - Received notification {"message": "Hello from Kaa!"} for topic with id 65538
```
Next, let's test sending data to Cassandra. This is pretty straightforward and doesn't require than just a few lines of code. Add these lines to your method:
```
kaaClient.setLogUploadStrategy(new RecordCountLogUploadStrategy(1));
TestLog log = new TestLog("Hello World!");
kaaClient.addLogRecord(log);
```
SetLogUploadStrategy(1) tells our application that we want to send logs as soon as we have at least one log ready to be sent. We create a new log containing only a string "Hello World", which follows our log schema configuration. Then we add that log to our Kaa client. Connect to your Kaa server and run the following commands to check that this works:
```
cqlsh
SELECT * FROM kaa.data;
```
If you followed my earlier guide, your output should be something like
```
application_token    | ts            | message_field
---------------------+---------------+-----------------
86313347162994893560 | 1470361364117 | Hello from Kaa!
```

Next, we will test events. For this part of this guide, we actually need to create two different kinds of applications: one to send the event and one to receive the event. First and foremost let's add this snippet to our method:
```
kaaClient.attachUser("id", "token", new UserAttachCallback()
{
    @Override
    public void onAttachResult(UserAttachResponse response) {
        LOG.info("Attach response {}", response.getResult());
    }
});
```
This attaches our client to an endpoint. ID and token can be anything you want, but make sure that the sender and receiver applications have exact same ID and token. Then we need to get our event class family information to be able to send and receive events. These two lines allow us to access our event in TestEventClassFamily.
```
EventFamilyFactory eventFamilyFactory = kaaClient.getEventFamilyFactory();
TestEventClassFamily tecf = eventFamilyFactory.getTestEventClassFamily();
```
In Kaa there are two ways to send an event: send the event to all endpoints, or just a specific endpoint. In this guide, I'll only show sending event to all endpoints and if you want to check out the other option I suggest that you read about it on [Messaging across endpoints](http://docs.kaaproject.org/display/KAA/Messaging+across+endpoints) on Kaa's documentation 
```
tecf.sendEventToAll(new SimpleEvent(1, "This is an event."));
```
This line sends our event to all endpoints. It's just that. Our SimpleEvent was configured having integer and string fields, so we will send 1 and "This is an event" string to our endpoints.

Receiving the event required an event listener. There's a little more lines of code to receive the event, but it's nothing too complicated:
```
tecf.addListener(new TestEventClassFamily.Listener() {
    @Override
    public void onEvent(SimpleEvent event, String source) {
        LOG.info("Received integer {} and message from {}", event.getNumber(), event.getMessage(), source);
    }
});
```
On this listener we override the abstract method onEvent for our SimpleEvent event. Then we write an output with the sent integer, message and source.

And that's it! You've created your first working Kaa application using notifications, events and logging. If you're hungry for more, check out [Programming guide](http://docs.kaaproject.org/display/KAA/Programming+guide) on Kaa's documentation.