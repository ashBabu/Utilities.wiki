### Set/Get position
In the Hierarchy window, create an object whose transform parameters are to be controlled via a C# script. Then in the Asset tab, right click -->create-->C# script. Attach it to the Gameobject in the hierarchy window by dragging & dropping.

```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class cs_script_name : MonoBehaviour
{
    public Vector3 startPosition; // this will add a field *startPosition* in Inspector Window
    // Start is called before the first frame update
    void Start()
    {
        transform.position = startPosition;
        
    }

    // Update is called once per frame
    void Update()
    {
        
    }
}
```

### Keyboard input
```cs
void Update()
{
    //if space key pressed down
    //print a message
    if (Input.GetKeyDown(KeyCode.Space))
        {
          Debug.Log("space Key");
        }
    //if ey key held down
    //print message
    if (Input.GetKeyDown(KeyCode.E))
        {
          Debug.Log("Holding E");
        }
    //if f key is lifted up
    //print f
    if (Input.GetKeyUp(KeyCode.F))
        {
          Debug.Log("f");
        }
}
```

### Mapping Keyboard input to Movement

```cs
[SerializeField]  this will add a field *_speed* in Inspector Window
private float _speed;
void Update()
{
    float horizontalInput = Input.GetAxis("Horizontal");
    transform.Translate(new Vector3(horizontalInput, 0, 0)) * _speed * Time.deltaTime);
}
```