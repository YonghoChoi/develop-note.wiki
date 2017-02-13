* Lucene에서 Field 클래스를 생성할 때, 인자로 전달되는 name값은 선택적으로 intern 메소드를 호출한다(Field 클래스의 internName이 true인 경우). intern을 하게 되면 new String()으로 생성한 문자열도 상수 취급하여 String pool로 들어가게 된다. 
```java
if (internName) // field names are optionally interned
      name = StringHelper.intern(name);
```
* new String()을 하는 경우 동일한 String이더라도 Heap 메모리에 각자 할당 되는데 intern을 사용하게 되면 String Pool에 들어가게 된다. 즉, Heap 메모리의 Permanent area(고정 영역)에 생성되어 java 프로세스가 종료될 때까지 상주하게 된다. 그래서 상수를 사용한 것과 같이 같은 문자열인 경우 String pool에서 가져와 하나의 문자열만 사용하게 된다.
* 하지만 intern 수행 시 내부적으로 new String()이 일어나며 String pool을 뒤지면서 equals하는 시간이 걸리므로 주의 해야한다.
lucene에서는 색인에 필요한 필드 값이 항상 존재해야 하고, 색인을 위한 메모리를 많이 사용하기 때문에 이러한 처리를 하는 것 같다.
* **결국 메모리를 아낄 수 있지만 시간이 소요됨.**