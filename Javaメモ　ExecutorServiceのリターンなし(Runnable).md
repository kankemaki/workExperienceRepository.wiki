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