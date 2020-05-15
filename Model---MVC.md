## Console로 만드는 뒤지는 MVC Practice

## UML 다이어그램
### View(콘솔 뷰)
CustomerMainView [ has a Controller]

-sc : Scanner

+CustomerMainView() //sc 초기화, has a 관계에 있는 컨트롤러 초기화

+addView():void

+findAllView():void

+findByIdView():void

+loginView():void 

+mainMenuView():void

+getSc():Scanner

### Controller 
CustomerControl

+addControl(Customer):void

+findAllControl():void

+findByIdControll(String):void

+loginControl(String id, String pwd):void

### Model
+add(Customer):void

+findAll():List<Customer>

+insert(Customer):void