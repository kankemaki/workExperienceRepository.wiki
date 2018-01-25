Javaでマルチスレッド処理をさせる時のExecutorServiceについてのメモ。スレッド内の処理でリターン値が必要な場合

1. まず、スレッドでの処理クラスを作成
```
package thread;

import java.util.concurrent.Callable;

public class TestCallable implements Callable<Long>{

	@Override
	public Long call() throws Exception {
		// スレッドIDを返却する
		return Thread.currentThread().getId();
	}
}
```

2. ```