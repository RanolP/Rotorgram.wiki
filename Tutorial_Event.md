# 이벤트 등록

이벤트 등록은 간단하게 이루어집니다.

당신의 봇에서 `registerListener()`를 호출하거나

Listener를 상속받은 객체를 `addListener()`로 추가해주면 됩니다.

onStart 함수를 보겠습니다.

```Java
@Override
public void onStart() {
	registerListener(AnEvent.class, e -> {
		// 이벤트를 처리하세요!
	})
}
```

혹은 다음과 같이도 가능합니다.

```Java
@Override
public void onStart() {
	addListener(new YourListener());
}

class YourListener extends Listener{
	{
		registerListener(AnEvent.class, e -> {
			// 이벤트를 처리하세요!
		})
	}
}
```

이벤트 목록은 [[이곳|Event]]에서 볼 수 있습니다.

[[이전 강의 (봇 만들기)|Tutorial]] [[다음 강의(메시지 받기)|Tutorial_RecieveMessage]]