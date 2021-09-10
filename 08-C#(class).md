C#(class, 접근지정자)
=========
1. class란?   
 클래스는 데이터와 메소드가 묶인 자료형 입니다.   

2. class 생성   
```

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Example01 : MonoBehaviour
{
    // Start is called before the first frame update
    void Start()
    {
        Student student = new Student("김은규", 28, "경기도");
        Debug.Log("이름 : " + student.GetName());
        Debug.Log("나이 : " + student.GetAge());
        Debug.Log("주소 : " + student.GetAddress());
    }

    // Update is called once per frame
    void Update()
    {
        
    }
}

public class Student
{
    // 멤버 변수
    private string name;
    private int age;
    private string address;

    // 생성자
    public Student(string iName, int iAge, string iAddress)
    {
        name = iName;
        age = iAge;
        address = iAddress;
    }

    // 메소드
    public string GetName()
    {
        return name;
    }

    public int GetAge()
    {
        return age;
    }

    public string GetAddress()
    {
        return address;
    }
}


```

3. 생성자란?   
 클래스를 만들때 호출됩니다. 주로 클래스의 멤버 변수를 초기화 할 때 사용됩니다.   
 <https://docs.microsoft.com/ko-kr/dotnet/csharp/programming-guide/classes-and-structs/constructors>   

4. 접근지정자란?   
 데이터에 접근할 수 있는 권한을 설정하는 역할을 합니다.   
 <https://blog.hexabrain.net/140>   