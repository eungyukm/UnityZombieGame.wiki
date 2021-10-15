체력 Bar 컨트롤   
============
1. 아래와 같이 코드를 작성합니다.   
```

using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;

public class PlayerHPBar : MonoBehaviour
{
    public Slider hpBar;

    public void Damage()
    {
        hpBar.value -= 0.1f;
    }

    public void Heal()
    {
        hpBar.value += 0.1f;
    }
    // Start is called before the first frame update
    void Start()
    {
        hpBar.value = 1;
    }
}

```

2. Slider를 연결합니다.   
![image](https://user-images.githubusercontent.com/86348187/137529164-f37b0d16-377c-40f7-b7a0-7300a7d273d6.png)   

3. Click 이벤트를 Heal메서드와 연결합니다.   
![image](https://user-images.githubusercontent.com/86348187/137529388-93d371ba-0f39-4c8a-b45a-caf6c65a3e6c.png)   

4. Click 이벤트를 Damage.  
![image](https://user-images.githubusercontent.com/86348187/137529537-a62e1431-0966-4855-9681-03aeb0d5c197.png)   