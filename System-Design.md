![Activity diagram describing the session loop in our system.](https://github.com/capi-bgu/Research/blob/master/project_book/figures/sys_activity.png?raw=true)

In the above diagram, we can see the main loop of our runtime. We gave as an example here the collection methods that we ended up using in our project. Still, the Collector threads can run any class that implements the `DataCollector` class as described above. 
When initializing the runtime, the user can specify the session length, and the End Session Timer will notify the collector threads to stop collecting at the end of each session. Once the collection threads are notified, all the collected data is aggregated, and we run the processor and finally save the data and start the next session. For every number of sessions, the system will need to ask the user for labels. 
The user of this library implements the mechanism for labeling. We will discuss our implementation in the following sections.

To coordinate, which collector needs to pass its data to what processor and where the processor needs to save its data, 
our init method accepts a graph of collectors, processors, and data handlers that the runtime will use as a dictionary. 
The graph is represented by a dictionary that contains the direction of data flow. For example, 
if we want the mouse collector to pass its data to the mouse processor and a unit processor, and finally save all the data into the SQLlite data handler. 
We would need to pass a dictionary that looks like the following:
```python
MouseCollector(): { 
    MouseProcessor(): [MouseDataHandler(self.out_path)],
    IdentityProcessor(): [RawDataHandler("MouseRawData", self.out_path)]
}
```