캐릭터 Input
============
01. 캐릭터 Input 스크립트를 생성합니다.   
![image](https://user-images.githubusercontent.com/86348187/132910014-4f7c14e0-aa9b-41ad-88dd-d08bcb1f13c1.png)   

02. 애래와 같이 캐릭터 입력을 받는 클래스를 생성합니다.   
```

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class CharacterInput : MonoBehaviour
{
    public string moveAxisName = "Vertical";
    public string rotateAxisName = "Horizontal";

    public float Move
    {
        get;
        private set;
    }

    public float rotate
    {
        get;
        private set;
    }

    // Update is called once per frame
    void Update()
    {
        Move = Input.GetAxis(moveAxisName);
        rotate = Input.GetAxis(rotateAxisName);        
    }
}

```

03. 캐릭터 입력을 받는(CharacterInput.cs)를 부착합니다.
![image](https://user-images.githubusercontent.com/86348187/132910858-e851d79b-6636-45de-b656-d2ec35eb9865.png)   

04. 캐릭터 움직임 코드를(CharacterMovment)아래와 같이 코드를 변경합니다.
```

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class CharacterMovment : MonoBehaviour
{
    public Animator animator;
    float speed = 8f;
    float turnSpeed = 90f;

    private CharacterInput characterInput;
    // Start is called before the first frame update
    void Start()
    {
        characterInput = GetComponent<CharacterInput>();
    }

    private void Update() 
    {
        Rotate();
        Move();
    }

    private void Rotate()
    {
        if(characterInput.rotate != 0)
        {
            Quaternion newRotation = Quaternion.Euler(0, characterInput.rotate * turnSpeed, 0);
            transform.rotation = Quaternion.Slerp(transform.rotation, transform.rotation * newRotation, Time.deltaTime);
        }
        else
        {
        }
    }

    private void Move()
    {
        Debug.Log("characterInput.move : " + characterInput.move);
        if(characterInput.move != 0)
        {
            Vector3 moveVector = characterInput.move * Vector3.forward;
            transform.Translate(moveVector * speed * Time.deltaTime);
            animator.SetBool("IsWalk", true);
        }
        else
        {
            animator.SetBool("IsWalk", false);
        }
    }
}


```