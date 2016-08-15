# Frequently Asked Questions

## When calling wifiP2pManager.connect(), does onSuccess() mean a connection was successfully made?
No. Action callbacks indicate whether the initiation of the action was a success or a failure. wifiP2pManager.connect() sends a connection request to the framework, and onSuccess() indicates that the initiation to connect was successful. 

https://developer.android.com/reference/android/net/wifi/p2p/WifiP2pManager.html#connect(android.net.wifi.p2p.WifiP2pManager.Channel, android.net.wifi.p2p.WifiP2pConfig, android.net.wifi.p2p.WifiP2pManager.ActionListener)


## Why does service discovery not work after a while?
There is a 120 second timeout. This blog also talks about it https://sphen.proxmobil.com/android-wi-fi-direct-service-discovery/


## Why does service discovery still not work sometimes?
“The Wi-Fi Direct Service Discovery stack had a habit of just stopping to work after some period of time. And once it stopped working the only way to get it working against was to reboot the phone.“ source
We have also experienced that phones from different manufacturers don't connect as consistently as similar phones do.  
http://thaliproject.org/androidWirelessIssues/


## Why does the DISCOVER_STATE_CHANGED intent get fired for peer discovery but not service discovery?
This is an open issue. 
https://code.google.com/p/android/issues/detail?id=206123


## Why can't I use some of the public fields and methods in WifiP2pManager, like wifiP2pManager.removePersistentGroup()?
Some fields and methods are marked with the @hide tag, which hides them from the SDK. This is an Android paradigm used to prevent certain APIs from being exposed in the SDK, for various reasons including security, stability, and API changes. 

However, it is possible to call the hidden methods using Java Reflection https://stackoverflow.com/questions/37628/what-is-reflection-and-why-is-it-useful. Wi-Fi Buddy has a method removePersistentGroups(), which uses Reflection to call wifiP2pManager.removePersistentGroup(). This method lists all the methods in WifiP2pManager, invokes "deletePersistentGroup" if it exists, and removes all possible persistent/remembered groups.