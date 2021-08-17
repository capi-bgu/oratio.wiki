Here we take a look at code from our collection system that uses this library.
First, let's take a look at the creation of the data pipeline:

```python
def run_core(self, request_label_func, core_end_callback=default_core_callback, num_sessions=0,
                 session_duration=1, ask_freq=1, use_camera=True, use_mouse=True, use_kb=True, use_metadata=True):
    if self.core_running():
        logging.warning("Can't run a working core")
        warnings.warn("Can't run a working core")
        return

    data_gatherers = {}
    if use_camera:
        camera_gatherer = {
            CameraCollector(fps=2, camera=0): {
                CameraProcessor(self.resources_path): [CameraDataHandler(self.out_path)]}
        }
        data_gatherers.update(camera_gatherer)
    if use_mouse:
        mouse_gatherer = {
            MouseCollector(): {MouseProcessor(): [MouseDataHandler(self.out_path)],
                                IdentityProcessor(): [RawDataHandler("MouseRawData", self.out_path)]}
        }
        data_gatherers.update(mouse_gatherer)
    if use_kb:
        kb_gatherer = {
            KeyboardCollector(): {KeyboardProcessor(): [KeyboardDataHandler(self.out_path)],
                                    IdentityProcessor(): [RawDataHandler("KeyboardRawData", self.out_path)]}
        }
        data_gatherers.update(kb_gatherer)
    if use_metadata:
        metadata_gatherer = {
            SessionMetaCollector(): {
                SessionMetaProcessor(self.resources_path): [SessionMetaDataHandler(self.out_path)],
                IdentityProcessor(): [RawDataHandler("MetaRawData", self.out_path)]}
        }
        data_gatherers.update(metadata_gatherer)

    self.labeler = NetworkLabeling(request_label_func)
    label_methods = [self.labeler]

    constant_labeler = ConstantLabelManager(labeling_methods=label_methods, ask_freq=ask_freq)
    database_managers = [SqliteManager(self.out_path)]

    core = Core(data_gatherers, self.out_path,
                num_sessions=num_sessions, session_duration=session_duration,
                database_managers=database_managers, label_manager=constant_labeler)

    self.core = core

    self.core_thread = Thread(target=self.__run_core, args=(core_end_callback,), name="core")
    self.core_thread.start()
```
As we can see first the pipeline graph is created using the `data_gatherers` dictionary.
We add the required collectors depending on the user's input.
Then we initialize the labeling method and the database and pass all these configurations to the `Core` class
that will run the system.
Finally, we run the system on a dedicated thread (`__run_core` simply calls `Core.run()`).