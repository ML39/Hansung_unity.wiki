1. EventManager를 추가

EventManager는 DontDestroyOnLoad객체로써 전체에 하나만 존재하고 씬을 변경하여도 파괴되지 않고 계속 유지된다.
EventManager에는 유니티 이벤트를 기록하는 Dictionary<string, UnityEvent> eventDictionary 가 있으며 
다양한 씬에서 이 딕셔너리에 이벤트를 추가하기 위해 static으로만든 StartListening(string eventName, UnityAction listener) 함수와
이벤트를 실행시켜 주기 위한 TriggerEvent(string eventName)함수가 있다.
각 씬에서 UnityAction으로 함수를 만들고 StartListening으로 등록을 하면 TriggerEvent를 사용하여 바로 실행을 할 수 있다.

2. 플레이어의 Email, 게임플레이 시간, 점수, 게임실행 시각을 기록하여 json 형식으로 기록

위에서 만든 EventManager를 이용하여 로그인 성공시, 게임 시작시, 게임 종료시 각각 이벤트를 만들어 
로그인 성공시에는 로그인한 사람의 이메일을 기록하고 게임 시작시 Time을 이용하여 시간 측정, 
게임 종료시 Time을 이용하여 시간을 측정하고 게임 시작 시간을 빼 게임 시간을 게산하고 게임 점수, 게임종료 시각을 기록한다.
그리고 게임 종료시에는 추가로 기록된 Email, 게임플레이 시간, 점수, 게임실행 시각을 UserInfo 클래스로 만들고 
JsonUtility.ToJson(user)를 이용하여 Json 형식으로 변경한다.

3. 변경한 json 형식을 UnityWebRequest를 이용하여 통신 (현재 에러 존재)

UnityWebRequest를 이용하여 json파일을 post하려고 하였으나 
post시 Internal Server Error 500이 발생하여 이 부분에 대한 문제 해결이 필요하다.

4. 게임의 변경점

EASY모드에서 동전을 먹는 이펙트를 에셋스토어에서 구한 별이 반짝이는 애니메이션으로 변경하였다.
이에 맞추어 굳이 동전일 필요가 없을 것이라고 생각하여 동전을 위의 애니메이션에 맞추어 별로 변경하였다.