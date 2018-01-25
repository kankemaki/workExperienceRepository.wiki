Javaでマルチスレッド処理をさせる時のExecutorServiceについてのメモ。
指定された遅延時間後、または周期的にコマンドの実行をスケジュールを作成する

1. まず、スレッドでの処理クラスを作成
```
package thread;


public class TestRunnable  implements Runnable {

	@Override
	public void run() {

		System.out.println("時間:" + String.valueOf(System.currentTimeMillis()) + " スレッドID:" + Thread.currentThread().getId());
	}
}

```

2. スレッドを実行するmainクラスを作成
概要としては、スレッド開始時間を、5秒後でその後10秒間隔で、実行させる。
60秒後に、上記スレッドを停止させる。
```
package main;

import java.util.concurrent.Executors;
import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.ScheduledFuture;
import java.util.concurrent.TimeUnit;

import thread.TestRunnable;

public class Main {

	public static void main(String[] args) {

                // スケジュール用のシングルスレッドExecutorインスタンスを作成
		ScheduledExecutorService   exe = Executors.newSingleThreadScheduledExecutor();

		// 開始時間
		System.out.println(System.currentTimeMillis());

		// 実行させたいスレッドのスケジュール間隔を設定し、実行(この実行から、5秒後に開始、10間隔で繰り返す)
		final ScheduledFuture<?> handle = exe.scheduleAtFixedRate(new TestRunnable() , 5, 10, TimeUnit.SECONDS);

		// 実行させた上記スケジュールを60秒後に止める
		exe.schedule(new  Runnable() { public void run(){handle.cancel(true);}}, 60, TimeUnit.SECONDS);
	}
}
```

3. 実行し、下記結果
```

```
