# developing own Lightshows
a lightweight example is `lightshows/clear.py`

## requirements/interface
* the module is a python **file**, stored in the `lightshows/` folder  
  *for example `lightshows/MyShow.py`*

* it must be registered in the list `__all__` in `lightshows/__init__.py`  
   *for example `__all__ = ['foo', 'bar', 'MyShow']`*

* it must be registered under `shows` in the `config.py` file  
  *for example `shows = {'foo': foo, 'bar': bar, 'MyShow': MyShow}`*

* There must be at least two functions implemented:
    * **`run(strip: APA102, conf, parameters: dict)`**:
       this function should execute the lightshow. The parameters are
         * `strip`: An [`APA102`](https://github.com/Yottabits/102shows/blob/master/server/drivers/apa102.py) object, which was already initialized and ready to use
         * `conf`: A `DefaultConfig.Configuration` object specific to this project
         * `parameters`: A `dict` filled with custom parameters for the show. They can be set by a JSON as payload of the start MQTT message

    * **`parameters_valid(parameters: dict) -> bool`**:
      this function always gets the same `parameters` as `run`. This function can give feedback to `MQTTControl` if the parameters are valid (`True`) or not (`False`). If `False` is returned, `run` will not be called with these parameters.