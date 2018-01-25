Javaでマルチスレッド処理をさせる時のExecutorServiceについてのメモ。
スレッド内の処理でリターン値が不要な場合

1. まず、スレッドでの処理クラスを作成
```
package thread;

public class TestRunnable  implements Runnable {
	@Override
	public void run() {
		System.out.println("時間:" + new Date().toString() + " スレッドID:" + Thread.currentThread().getId());
	}
}
```
2. スレッドを実行するmainクラスを作成
```
package main;

import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

import thread.TestRunnable;

public class Main {
	public static void main(String[] args) {
		ExecutorService exec = Executors.newSingleThreadExecutor();
		for (int i = 0; i < 5; i++) {
			exec.submit(new TestRunnable());
		}
}
```
3.実行し、結果
```
時間:Thu Jan 25 10:50:04 JST 2018 スレッドID:8
時間:Thu Jan 25 10:50:04 JST 2018 スレッドID:8
時間:Thu Jan 25 10:50:04 JST 2018 スレッドID:8
時間:Thu Jan 25 10:50:04 JST 2018 スレッドID:8
時間:Thu Jan 25 10:50:04 JST 2018 スレッドID:8
```
シングルスレッドなので、全て同じスレッドID

複数スレッドに変更してみる。
mainクラスを下記に書き換える。(Executors生成時のインスタンスを変更し、引数にスレッド数を指定。またループ回数を5から15回に変更)
```
package main;

import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

import thread.TestRunnable;

public class Main {

	public static void main(String[] args) {

		ExecutorService exec = Executors.newFixedThreadPool(5);

		for (int i = 0; i < 15; i++) {
			exec.submit(new TestRunnable());
		}

	}

}
```

実行すると下記結果。5種類のスレッドが存在することが確認できる
```
時間:Thu Jan 25 10:59:10 JST 2018 スレッドID:10
時間:Thu Jan 25 10:59:10 JST 2018 スレッドID:8
時間:Thu Jan 25 10:59:10 JST 2018 スレッドID:10
時間:Thu Jan 25 10:59:10 JST 2018 スレッドID:12
時間:Thu Jan 25 10:59:10 JST 2018 スレッドID:10
時間:Thu Jan 25 10:59:10 JST 2018 スレッドID:11
時間:Thu Jan 25 10:59:10 JST 2018 スレッドID:10
時間:Thu Jan 25 10:59:10 JST 2018 スレッドID:11
時間:Thu Jan 25 10:59:10 JST 2018 スレッドID:10
時間:Thu Jan 25 10:59:10 JST 2018 スレッドID:9
時間:Thu Jan 25 10:59:10 JST 2018 スレッドID:10
時間:Thu Jan 25 10:59:10 JST 2018 スレッドID:9
時間:Thu Jan 25 10:59:10 JST 2018 スレッドID:11
時間:Thu Jan 25 10:59:10 JST 2018 スレッドID:12
時間:Thu Jan 25 10:59:10 JST 2018 スレッドID:8
```