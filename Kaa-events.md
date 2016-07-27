# Kaa events

## What are events?

In Kaa, events are a component used for delivering configurable messages across connected devices. Events allow for passing parameters from application to application, allowing them to exchange data. This also makes it possible to create admin applications to configure other applications.

Events are created as event classes. These event classes can later be combined to event class families, which are basically just groups of individual events. Event class families can then be mapped to applications, which is known as event family mapping.

To describe events in a simple way, let's imagine a class in object-oriented programming. An event class is one method in that OOP class. Event class family is the whole class: all the methods and parameters that the methods use. Event class mapping in turn is how the class communicates with the rest of the application. Defining this communicating isn't needed in OOP, but it is needed in Kaa.

## How are events created?

Events are created using a certain kind of schema. This is an example of the schema:

```
{
    "namespace": "com.company.project",
    "type": "record",
    "classType": "event",
    "name": "SimpleEvent1",
    "fields": [
        { "name": "field1", "type": "int"},
        { "name": "field2", "type": "string"}
    ]
}
```
Namespace defines the namespace from where the event is found in the SDK. Type is the event type; permitted values for type are record, enum and fixed. ClassType tells if the event is a single event which can be used as it is, or an object that can be used in other events. Name is just the name for the event, and fields is an array of all the fields the event uses.

Here is another example which shows using event objects in another event:
```
[
    {
        "namespace": "com.company.project",
        "type": "enum",
        "classType": "object",
        "name": "SimpleEnumObject",
        "symbols" : ["ENUM_VALUE_1", "ENUM_VALUE_2", "ENUM_VALUE_3"]
    },
    {
        "namespace": "com.company.project",
        "type": "record",
        "classType": "object",
        "name": "SimpleRecordObject",
        "fields": [
            { "name": "field1", "type": "int" },
            { "name": "field2", "type": "string" }
        ]
    },
    {
        "namespace": "com.company.project",
        "type": "record",
        "classType": "event",
        "name": "ComplexEvent",
        "fields": [
            { "name": "field1", "type": "com.company.project.SimpleEnumObject" },
            { "name": "field2", "type": "com.company.project.SimpleRecordObject" }
        ]
    }
]
```
Here, SimpleEnumObject and SimpleRecordObject are created as objects. Then, an event named ComplexEvent is created. This event uses the first two object events as its fields. Each event is separated with a comma and they are listed inside an array. Events belonging to the same application should use the same namespace.

Event classes are then grouped into event class families. Event class family schema is similar event class schemas, and the basic event class family schema looks like this:

```
[
    {
        "namespace": "com.company.project.family1",
        "name": "SimpleObject",
        "type": "record",
        "classType": "object",
        "fields": [
            { "name": "field1", "type": "int" },
            { "name": "field2", "type": "string" }
        ]
    },
    {
        "namespace": "com.company.project.family1",
        "name": "SimpleEvent",
        "type": "record",
        "classType": "event",
        "fields": [
            { "name": "field1", "type": "int" },
            { "name": "field2", "type": "string" }
        ]
    },
    {
        "namespace": "com.company.project.family1",
        "name": "ComplexEvent",
        "type": "record",
        "classType": "event",
        "fields": [
            { "name": "field1", "type": "com.company.project.family1.SimpleObject" },
            { "name": "field2", "type": "string" }
        ]
    }
]
```
As you can see, the event class family schema looks identical to the event class schema. This is because event class family is just a group of event classes.
Here the namespace, name, type, classtype and fields are properties of the event class. Name, namespace and class name for the event class family must be given using the Administration UI or Kaa REST API.

## Event creation using Administrator UI

Next I'm going to show how to create events using Kaa Administrator UI. All these steps can also be done with Kaa REST API, and if you're more interested in that I have a separate guide [here]().

To create a new event class family, open the **Event class families** view. In this ciew, click **Add ECF** and a new view will open. Fill in the required fields and click **Add**. This will create a new event class family and open a new view.

In the **Event class family** view click **Add schema** button. In the **Add event class family schema** view you can either upload your schema file or input it manually. Manually adding your schema is really straightforward.

Great, so now you have your event class family ready. Next we will log into our tenant developer account. Select your application from the **Applications** list and then select **Event family mappings**. We will create a mapping for your application, so it your event class family will be included to your SDK.

Click the **Add event family mapping** button and select your event class family from the **Event class family** dropdown. Your events will be visible below the **Event map** box with **Action** dropdown. This dropdown has three values: **Source**, **Sink** and **Both**. These determine if your application can send, receive or do both of these actions. After you've decided which one is the best for your application, click the **Add** button and you're done. Adding an event family mapping is as easy as that!

## Using events

Using events in your code is pretty straightforward. After downloading and adding the SDK to your project you need to import the event and the event class family. For example, in Java importing an event and event class family works like this:

```

import com.company.project.family1;
import com.company.project.SimpleEvent;
```
Com.company.project is the namespace and SimpleEvent1 is the name defined in the event class schema, and family1 is the class name for the event class family. EventFamilyFactory is a component in Kaa that handles event class families.

Sending an event works like this:

```
import org.kaaproject.kaa.client.event.EventFamilyFactory;
EventFamilyFactory eventFamilyFactory = kaaClient.getEventFamilyFactory();
TestEventClassFamily tecf = eventFamilyFactory.getTestEventClassFamily();
SimpleEvent event = new SimpleEvent(1, "Hello World");
tecf.sendEventToAll(event);
```
First, you need to import EventFamilyFactory. EventFamilyFactory is a component in Kaa that handles event class families. This example creates an instance of EventFamilyFactory. The instance is used to get our event class family, which has a class name TestEventClassFamily. Then we create an instance of our SimpleEvent named event and pass values 1 and Hello World to its fields. Then we call a method sendEventToAll() to send our event to all endpoints using TestEventClassFamily. It's also possible to send the event to only specified target by using the target's endpoint keyhash.

```
tecf.sendEvent(event, keyhash);
```

Receiving events is a bit different instead. To receive events you need to add an event listener to your event class family instance in your code and create methods for all events that the event class family has.

Here's a simple example on how to do this in Java:

```
public static void receiveEvents(){
    EventFamilyFactory eventFamilyFactory = kaaClient.getEventFamilyFactory();
    TestEventClassFamily tecf = eventFamilyFactory.getTestEventClassFamily();
    tecf.addListener(new TestEventClassFamily.Listener() {
        @Override
        public void onEvent(SimpleEvent event, String source) {
            // Method functionality
            int number = event.getField1();
            String text = event.getField2();
        }
    });
}
```
First two lines are the same as in the example above. Then we add an event listener to our event class family instance and override all abstract methods. In our method, we can pass the parameters from the received events to new variables.
