I am taking the example of a Livox Mid360 lidar. Its frame rate is 10 Hz. This means that every `1/10 = 0.1 s = 100 ms`, it is rotating one full circle or 360 degrees. When it completes one full rotation, the points that are reflected back are captured by the receiver and packed into a array. During this short time interval of 100 ms if the robot carrying the lidar moves, then the points wont be captured from the position where they were emitted causing skewing, meaning straight walls appear curved
<img width="625" height="401" alt="image" src="https://github.com/user-attachments/assets/96d4c01a-3997-433a-8671-7969d5679803" />

As per livox Mid360 [spec](https://www.livoxtech.com/mid-360/specs), there are 200,000 points emitted per second. This means in a 0.1 s (100 ms), it emits 20,000 points. So when you run the command `ros2 topic echo --once /lidar/points`, you can see `height: 1` and `width: 19968`. This means that out of 20,000 points emitted, 19968 were reflected back. So this 20,000 is the theoretical limit of the max points in the width field.

<img width="1149" height="501" alt="image" src="https://github.com/user-attachments/assets/3cfa18bf-c23c-4d4d-b5d2-c5eabab80c8d" />

<img width="927" height="620" alt="image" src="https://github.com/user-attachments/assets/1e242310-cb2a-46fa-8160-ef2201ca3cda" />


<img width="927" height="620" alt="image" src="https://github.com/user-attachments/assets/7fdaca86-2b0b-4006-84be-e4885bdd9e73" />


<img width="855" height="761" alt="image" src="https://github.com/user-attachments/assets/20308925-9f4a-4467-8dda-02df6382a359" />


<img width="877" height="758" alt="image" src="https://github.com/user-attachments/assets/61aff6e5-8844-4cfc-bc8a-5abd0a42b009" />

<img width="963" height="765" alt="image" src="https://github.com/user-attachments/assets/c0a37179-54f2-4536-bf31-eedcd2a86276" />


<img width="963" height="765" alt="image" src="https://github.com/user-attachments/assets/970a785f-90fd-4bba-816b-5b503705b84b" />


