1. [Launch all of the quad code on the quad](https://github.com/cmu-quadcopter/Kumquad/wiki/Running-the-Quadcopter-Software)
2. You should see ``/mv_25000820`` (or child topics) as a topic when you run ``rostopic list``
3. Run the command ``rosrun rqt_reconfigure rqt_reconfigure`` somewhere that can show GUIs (same place you'd launch rviz)
4. Select the topic ``/mv_25000820`` (not one of its children)
5. Edit ``expose_us`` to set the desired exposure length in microseconds (smaller number -> less blurry but darker photos), or check the ``aec`` checkbox to let the camera set it automatically (and change it automatically over time)

![](https://github.com/cmu-quadcopter/wiki-photos/blob/master/aeccircled.png)