1. EventManager를 추가
EventManager는 DontDestroyOnLoad객체로써 전체에 하나만 존재하고 씬을 변경하여도 파괴되지 않고 계속 유지된다.
EventManager에는 유니티 이벤트를 기록하는 Dictionary<string, UnityEvent> eventDictionary 가 있으며 
다양한 씬에서 이 딕셔너리에 이벤트를 추가하기 위해 static으로만든 StartListening(string eventName, UnityAction listener) 함수와
이벤트를 실행시켜 주기 위한 TriggerEvent(string eventName)함수가 있다.
각 씬에서 UnityAction으로 함수를 만들고 StartListening으로 등록을 하면 TriggerEvent를 사용하여 바로 실행을 할 수 있다.

2. 플레이어의 Email, 게임플레이 시간, 점수, 게임실행 시간을 기록하여 json 형식으로 기록
위에서 만든 EventManager를 이용하여 로그인 성공시, 게임 시작시, 게임 종료시 각각 이벤트를 만들어 