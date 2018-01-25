Javaでマルチスレッド処理をさせる時のExecutorServiceについてのメモ。
指定された遅延時間後、または周期的にコマンドの実行スケジュールを作成する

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

		ScheduledExecutorService   exe = Executors.newSingleThreadScheduledExecutor();

		System.out.println("開始時間:" + System.currentTimeMillis());

		// 実行させたいスレッドのスケジュール間隔を設定し、実行
		final ScheduledFuture<?> handle = exe.scheduleAtFixedRate(new TestRunnable() , 5, 10, TimeUnit.SECONDS);

		// 実行させたスケジュールを1分後に止める
		exe.schedule(
		// 第一引数で、実行しているスケジュールのキャンセル処理と、終了ログを実施するRunnableのインスタンスを生成
		// 第二引数で、このスケジュールの実行時間(今回は60指定)
		// 第三引数で、第二引数の単位指定
		new  Runnable() {
			public void run() {
				handle.cancel(true);
				System.out.println("終了時間:" + System.currentTimeMillis());
			}
		},
		60,
		TimeUnit.SECONDS);
	}
}
```

3. 実行し、下記結果
```
開始時間:1516855531600
時間:1516855536604 スレッドID:8
時間:1516855546603 スレッドID:8
時間:1516855556604 スレッドID:8
時間:1516855566603 スレッドID:8
時間:1516855576603 スレッドID:8
時間:1516855586604 スレッドID:8
終了時間:1516855591607
```
scheduleAtFixedRateメソッドは定期間隔である。
scheduleWithFixedDelayメソッドは、実行が終わってから何秒後に実行させる場合使用する。
