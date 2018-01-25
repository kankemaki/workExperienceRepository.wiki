Javaでマルチスレッド処理をさせる時のExecutorServiceについてのメモ。スレッド内の処理でリターン値が必要な場合

1. まず、スレッドでの処理クラスを作成
```
package thread;

import java.util.Date;
import java.util.concurrent.Callable;

public class TestCallable implements Callable<String>{

	@Override
	public String call() throws Exception {

		// 返却文字列生成
		String result =  "時間:" + new Date().toString() + " スレッドID:" + Thread.currentThread().getId();
		return result;
	}
}
```

2. スレッドを実行するmainクラスを作成
```
package main;

import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

import thread.TestCallable;

public class Main {

	public static void main(String[] args) {

		ExecutorService exec = Executors.newFixedThreadPool(5);

		// スレッド処理結果を格納
		List<Future<String>> list = new ArrayList<Future<String>>();

		for (int i = 0; i < 15; i++) {
			Future<String> result = exec.submit(new TestCallable());
			list.add(result);
		}

		for (Future<String> future : list) {
			System.out.println(list);
		}
	}
}
```
3. 実行し、下記結果
```
時間:1516846818529 スレッドID:8
時間:1516846818529 スレッドID:9
時間:1516846818529 スレッドID:10
時間:1516846818530 スレッドID:11
時間:1516846818530 スレッドID:12
時間:1516846818530 スレッドID:11
時間:1516846818530 スレッドID:9
時間:1516846818530 スレッドID:10
時間:1516846818530 スレッドID:9
時間:1516846818530 スレッドID:10
時間:1516846818530 スレッドID:8
時間:1516846818530 スレッドID:10
時間:1516846818530 スレッドID:11
時間:1516846818530 スレッドID:10
時間:1516846818530 スレッドID:11
```
