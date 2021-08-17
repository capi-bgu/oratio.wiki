As we mentioned before, as part of our effort to create a data collection system for our project,
we created a library that could handle the data collection independently of the user interface or even the type of data. 
The library is essentially a runtime meant to run on the user's computer and allows different data types to be collected. 
The library exposes a simple API that enables users to implement their data collection, 
processing, and saving mechanisms and provides the data collection and processing we needed for our project. Following is a description of 
the functionality the library provides: 

* We provide a generic data collector class that can be loaded into the runtime:
    ```python
    class DataCollector(ABC):

        def __init__(self):
            self.collect = True
            self.data = list()

        @abstractmethod
        def start_collect(self):
            ...

        @abstractmethod
        def stop_collect(self):
            ...
    ```
    This class should implement the start and stop collect methods and save the data into the `self.data` variable where the runtime will be able to use it for the processing step.

* We provide a generic data processor that the runtime provides with the data collected in the  collector at the end of each session (discussed later):
    ```python
    class DataProcessor(ABC):

        def __init__(self):
            super().__init__()
            self.features = None

        @abstractmethod
        def process_data(self, data, session):
            ...
    ```
    This class should implement the `process_data` method, receiving the data from the collector and session object. This method should not take long to execute as it runs between sessions, and taking too long could disrupt the data collection process. The runtime should not exceed one second, though this is hard to verify due to users having different hardware. By the end of the processing, the resulting features should be set into the `self.features` object 
    as a map of $name \rightarrow feature$.

* We provide an abstraction over data preseistance in order to allow users to save the collected data in any way they choose:
    ```python
    class DataHandler(ABC):

        def __init__(self, path):
            super().__init__()
            self.path = path

        @abstractmethod
        def save(self, data):
            ...

        @abstractmethod
        def create_data_holder(self, i=-1):
            ...

    class DatabaseManager(DataHandler):

        def __init__(self, path):
            super().__init__(path)
            self.path = path

        def save(self, data):
            ...

        @abstractmethod
        def save_session(self, session):
            ...

        @abstractmethod
        def create_data_holder(self, i=-1):
            ...

        @abstractmethod
        def ask(self, query):
            ...

        @abstractmethod
        def __len__(self):
            ...
    ```
    The user should implement two classes to specify a custom destination for the data. The user should implement the `DatabaseManager` 
    class once for each data destination. For example, if we would like to save the data into a local SQLite database and a remote PostgreSQL server, 
    we will need to implement the class once for SQLite and once for PostgreSQL. 
    The user would need to implement `ask` to send a query to the appropriate database and return the result.
    The `save_session` method should implement the saving of a session object to the database.
    The `create_data_holder` method is called by the runtime on initialization and should create the database/table required to save the session later.
    Finally, the `__len__` method should return the number of sessions held in the database. 
    The `DataHandler` class should be implemented for each type of data that needs to be saved. Here the `save` method should handle the saving of the data that came from the processor, and the `create_data_holder` should create the table/collection where the data needs to be saved.