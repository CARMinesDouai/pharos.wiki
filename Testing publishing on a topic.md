1. Create a fresh image
  ```bash
  $ pharos create dummy
  ```

2. Turn off proxy by 
  ```smalltalk
  ProxySwitch off
  ```
  or
  ```smalltalk
  NetworkSystemSettings useHTTPProxy: false
  ```

3. Write the following script
  ```smalltalk
  DummyPackage>>scriptTest
  |publisher|
  publisher := self controller node
                      topicPublisher: '/example/string'
                      typedAs: 'std_msgs/String'.  

  1 second wait. "sometimes giving one second before start publishing makes it work."

  15 timesRepeat: [
      1 second wait.
      publisher send: [:string | 
          string data: 'You are receiving data :-)'.
          self log: 'ping'.
      ].
      self log: '  pong'.
  ].
  ```

4. Then execute it in a workspace: `DummyPackage new scriptTest`. It will start appearing 'pong' on the terminal you are running pharo.

5. In an other terminal run 'rostopic echo /example/string' and it should start showing and you should see data by the echo.

  ```bash
  ...
  pong
  pong
    ping
  pong
    ping
  pong
    ping
  ```

6. If it does, you are done. If not, when executing the script, inspect it and go to the instance of PhaROSOutPutChannel and check the subscribers through the message `subscribers`, it shouldn't be empty.