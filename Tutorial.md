# 봇 만들기
봇을 만들기 위해선 먼저 봇이 될 클래스를 작성해야합니다.

```Java
public class YourBot extends TelegramBot {

}
```

다음과 같이 TelegramBot을 상속해주세요.

봇이 시작될 때에는 onStart 함수가 호출됩니다.

onStart 함수에서 여러 작업을 하는 것이 좋습니다.

```Java
public class YourBot extends TelegramBot {
	@Override
	public void onStart() {
		// 여러 작업을 하세요.
	}
}
```

그 후 당신의 메인 클래스에서 다음 함수를 호출하세요.

```Java
Static.startBot(YourBot.class, "당신의 봇 토큰을 이 곳에 넣으세요!");
```

당신은 봇 서버를 생성하였습니다!

[[다음 강의 (이벤트란?)|Tutorial_Event]]