# Service#

## Summary ##
A Service receives events, performs some action, and may optionally generate events. All event traffic for a service is routed through an EventQueueInterface, which is returned by the mandatory method getEventQueueInterface(). 

## What does a Service do?##
A service performs two actions through its EventQueueInterface:
* Registering/Unregistering its own EventHandlers
* Registering/Unregistering its own EventSources

## How to Write##
A service should implement the Service interface. Generally speaking a service will register at least one EventHandler which filters Events on the EventQueue and performs the action provided by the service. A service also generally registers an event source which is where Events are sent to the EventQueue. When a service becomes unavailable its EventQueueInterface is removed from the EventQueue effectively removing the service from the EventQueue.