# Data Manager / Data Table

데이터 매니저는 응용 프로그램 내에서 .csv 파일에 있는 데이터들을 사용할 수 있도록 하는 싱글톤 클래스입니다.

## Features
- .csv 파일을 읽어들이고 로딩한 데이터들을 메모리에 저장
- 메모리에 저장된 데이터들에 접근해 사용하고 수정
- 작업이 끝난 데이터들을 메소드를 통해 저장
- 새로운 데이터 파일을 만들어 저장

## Example
- 데이터 파일 로딩 및 저장 예시
```c++
    // 데이터들이 저장되어 있는 폴더 지정
    DATA->Init("D:/Contents/Data"); 

    // 파일명을 통해 .csv 파일을 읽어들여 DataSheet 구조체에 담아 저장
	DATA->LoadSheetFile("sample.csv"); 

    // 데이터 시트를 통해 카테고리를 추가하거나, 아이템을 추가할 수 있다.
	auto sheet = DATA->LoadSheet("sample.csv");
	sheet->AddCategory("HP");
	sheet->AddCategory("MP", "20");
	sheet->AddItem("Bow");
	
    // 데이터 시트에서 아이템을 불러와 데이터에 접근할 수있다.
        
	auto item = sheet->LoadItem("Bomb");
	item->GetValue("Speed");
	item->SetValue("Damage", "2000");
	
	// 주의사항
        // - 아이템을 만들면 같이 생성되는 Name의 경우 DataItem의 SetValue 메소드가 아닌 
        //   DataSheet의 SetItemName를 사용해 변경한다.
	sheet->SetItemName("Bomb", "Knife");

   // 데이터 시트를 파일로써 저장한다.
	DATA->SaveSheetFile("sample.csv");
	
	// 모든 시트를 저장한다. (DATA->Release시에도 자동으로 실행된다.)
	DATA->SaveAll();
```
- 응용 프로그램 안에서 새로운 데이터 시트 파일 만들기 & 다른 이름으로 저장하기
```c++
    DATA->Init("D:/Contents/Data");

    // 메모리에 새로운 데이터 시트를 생성한다.
	auto sheet = DATA->AddNewSheet("sample3.csv");

    // 데이터 시트에 새로운 카테고리를 추가한다.
	sheet->AddCategory("HP");
	sheet->AddCategory("MP");

    // 데이터 시트에 새로운 아이템들을 추가하고 카테고리 값들을 설정한다.
	auto zombie = sheet->AddItem("Zombie");
	zombie->SetValue("HP", "100");
	zombie->SetValue("MP", "50");

	auto people = sheet->AddItem("People");
	people->SetValue("HP", "200");
	people->SetValue("MP", "100");

    // 작업을 마친 후, 데이터 시트를 새로운 이름으로 저장한다.
	DATA->SaveSheetFileAs("sample3.csv", "sample4.csv");
	
	DATA->SaveAll();
```