---
title: "Flutter 实战｜从 Widget 树到网络列表"
date: "2026-12-30"
updatedAt: "2026-12-30T05:18:14Z"
author: "Admin"
summary: "使用 Dart 与 FutureBuilder 构建带加载、空数据、失败重试和单元测试的跨端任务列表。"
tags: "Flutter,Dart,移动端,网络请求"
---

# Flutter 不是把 React 或 Vue 换成 Dart

Flutter 使用 Widget 描述界面，并通过自己的渲染机制绘制 UI，不依赖浏览器 DOM。Flutter Web 是例外部署形态，运行在浏览器环境中并受浏览器网络限制。移动端组件看起来很像普通对象，实际上 Widget 是对界面的配置描述，框架负责 Element 的生命周期及更底层的渲染工作。

本篇使用公共示例接口练习展示任务列表（不上传个人数据）。重点掌握组件生命周期、异步数据和可测试的网络层。

![Flutter 数据流](./flow.svg)

### Widget、Element 和 RenderObject 的关系

![Flutter 组件树与约束布局](./widget-tree.svg)

- Widget 是不可变的配置描述，比如 Text 的文字和样式。
- Element 保存 Widget 在树中的身份，并关联生命周期和构建过程。
- RenderObject 在渲染阶段执行布局、绘制与命中检测；不是每个 Widget 都对应一个独立 RenderObject。

当 setState 请求更新时，Widget 可以重新创建，框架按位置、类型和 key 复用已有 Element 与 State。也因此，把列表索引当成身份容易造成具有局部状态的行在排序后错位；本例使用 ValueKey(task.id)。

## 1. 环境和项目

安装 Flutter SDK 以及目标平台工具链，先确认：

```bash
flutter doctor
flutter create flutter_tasks
cd flutter_tasks
flutter pub add http
flutter devices
flutter run
```

可选择 Android 模拟器、iOS 模拟器（需要 macOS 和 Xcode）、支持的桌面设备或 Chrome。使用 Android/iOS 的真实设备前需完成各自工具链配置。

## 2. 数据模型与请求层

`lib/task_repository.dart`：

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;

class Task {
  final int id;
  final String title;
  final bool done;

  const Task({
    required this.id,
    required this.title,
    required this.done,
  });

  factory Task.fromJson(Map<String, dynamic> json) {
    return Task(
      id: json['id'] as int,
      title: json['title'] as String,
      done: json['completed'] as bool,
    );
  }
}

class TaskRepository {
  final http.Client client;
  TaskRepository(this.client);

  Future<List<Task>> fetchTasks() async {
    final uri = Uri.https(
      'jsonplaceholder.typicode.com',
      '/todos',
      {'userId': '1'},
    );
    final response = await client.get(uri)
        .timeout(const Duration(seconds: 10));
    if (response.statusCode != 200) {
      throw Exception('HTTP ${response.statusCode}');
    }
    final raw = jsonDecode(utf8.decode(response.bodyBytes)) as List;
    return raw.map((json) =>
      Task.fromJson(json as Map<String, dynamic>)).toList();
  }
}
```

为何需要 Task.fromJson？HTTP 返回的数据在运行时没有 Dart 类型保障，将它解析为对象后，UI 代码就不必到处写 `json['title']`。如果字段类型错误，解析会抛出异常，由界面错误状态接管。正式项目还需要更细致地处理不同的错误类型。

该接口的数据字段为 completed；若换成 [NestJS 任务 API](/blog/web-development/nest-task-api)，对应字段应改为 done，并配置自己的 API 地址。

## 3. 创建异步页面

替换 `lib/main.dart`：

```dart
import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;
import 'task_repository.dart';

void main() => runApp(const TasksApp());

class TasksApp extends StatelessWidget {
  const TasksApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      title: '任务清单',
      home: TasksPage(),
    );
  }
}

class TasksPage extends StatefulWidget {
  const TasksPage({super.key});

  @override
  State<TasksPage> createState() => _TasksPageState();
}

class _TasksPageState extends State<TasksPage> {
  late final http.Client _client;
  late final TaskRepository _repository;
  late Future<List<Task>> _future;

  @override
  void initState() {
    super.initState();
    _client = http.Client();
    _repository = TaskRepository(_client);
    _future = _repository.fetchTasks();
  }

  void _reload() {
    setState(() { _future = _repository.fetchTasks(); });
  }

  @override
  void dispose() {
    _client.close();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('任务清单'),
        actions: [
          IconButton(onPressed: _reload,
            icon: const Icon(Icons.refresh), tooltip: '刷新'),
        ],
      ),
      body: FutureBuilder<List<Task>>(
        future: _future,
        builder: (context, snapshot) {
          if (snapshot.connectionState != ConnectionState.done) {
            return const Center(child: CircularProgressIndicator());
          }
          if (snapshot.hasError) {
            return Center(
              child: Column(
                mainAxisSize: MainAxisSize.min,
                children: [
                  const Text('加载失败，请检查网络'),
                  ElevatedButton(onPressed: _reload,
                    child: const Text('重试')),
                ],
              ),
            );
          }
          final tasks = snapshot.data ?? const <Task>[];
          if (tasks.isEmpty) {
            return const Center(child: Text('暂无任务'));
          }
          return ListView.builder(
            itemCount: tasks.length,
            itemBuilder: (context, index) {
              final task = tasks[index];
              return ListTile(
                key: ValueKey(task.id),
                leading: Icon(task.done
                  ? Icons.check_circle : Icons.radio_button_unchecked),
                title: Text(task.title),
                subtitle: Text(task.done ? '已完成' : '进行中'),
              );
            },
          );
        },
      ),
    );
  }
}
```

StatelessWidget 表示自身不持有可变的 State；StatefulWidget 提供与 Widget 实例位置相关的 State 对象。页面调用 setState，框架调度新的 build。不要在 build 中直接创建请求，否则父组件重建可能重复发起请求。

FutureBuilder 监听当前 Future，旧 Future 被替换后不会再更新它的结果快照；但等待新 Future 时可能暂时保留上一份 data/error，所以按 ConnectionState 先判断加载状态。停止观察或 Future.timeout 不会自动取消底层 HTTP 请求。实际请求仍需设置超时、控制重复刷新，并按所用客户端支持的取消机制结束操作。

### 为什么 ListView 放进 Column 后就报布局错误？

Flutter 布局大致遵循父组件向子组件传递尺寸约束、子组件确定尺寸、父组件决定位置的流程。Scaffold 的 body 已为 ListView 提供有限空间；如果再包一层 Column，并把 ListView 作为普通子项，Column 在纵向测量时可能给出无界约束，ListView 无法决定自己的 viewport 高度。

例如添加统计标题时，正确给滚动区域分配剩余高度：

```dart
// 用这个片段替换 FutureBuilder 成功分支的 return：
return Column(
  children: [
    Padding(
      padding: const EdgeInsets.all(12),
      child: Text('共 ${tasks.length} 项'),
    ),
    Expanded(
      child: ListView.builder(
        itemCount: tasks.length,
        itemBuilder: (context, index) {
          final task = tasks[index];
          return ListTile(key: ValueKey(task.id), title: Text(task.title));
        },
      ),
    ),
  ],
);
```

不要将 Expanded 再塞到一个本身没有有限高度的纵向滚动区域。若整个页面需要标题与列表共同滚动，使用 CustomScrollView/SliverList 是更合适的后续方案。

### State 生命周期和异步边界

| 方法 | 职责 |
| --- | --- |
| initState | 初始化与当前 State 共生的 Client、Future |
| didChangeDependencies | 初始化或更新依赖 InheritedWidget 的工作 |
| didUpdateWidget | 同一 State 收到父组件的新配置，如用户 ID 改变时重新查询 |
| build | 根据状态构建 Widget，不直接访问网络 |
| dispose | 关闭 Client、订阅或定时器，释放资源 |

若不用 FutureBuilder，而是自己 await 请求后写 State，await 期间用户可能离开页面，此时应检查 mounted。但 mounted 只防止卸载后的 setState，并不保证请求仍对应最新参数。当前示例选择 FutureBuilder 自动管理 Future 身份。

### 平台网络要点

- Android：检查 `android/app/src/main/AndroidManifest.xml` 在 manifest 层级有 `<uses-permission android:name="android.permission.INTERNET" />`。
- macOS：检查 DebugProfile 和 Release entitlements 有 `com.apple.security.network.client` 的 true 权限。
- iOS：生产环境使用 HTTPS。不要为了调试全局禁用 App Transport Security。
- Flutter Web：仍由浏览器检查 CORS；APP 原生端不受浏览器同源策略约束。
- Android 模拟器访问宿主机通常使用 10.0.2.2，而非 localhost。仅用于本地调试，真实设备或局域网地址需按网络环境配置，后端绑定地址也必须可达。

## 4. 使用 MockClient 测试网络层

无需访问真实网络也能测试数据解析和异常。将脚手架默认的 `test/widget_test.dart` 删除或改造成实际任务列表测试，新建 `test/task_repository_test.dart`：

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:http/http.dart' as http;
import 'package:http/testing.dart';
import 'package:flutter_tasks/task_repository.dart';

void main() {
  test('解析任务列表', () async {
    final client = MockClient((request) async {
      expect(request.url.path, '/todos');
      return http.Response(
        '[{"id":1,"title":"task","completed":true}]',
        200,
      );
    });
    addTearDown(client.close);
    final tasks = await TaskRepository(client).fetchTasks();
    expect(tasks.single.title, 'task');
    expect(tasks.single.done, isTrue);
  });

  test('非 200 响应报错', () async {
    final client = MockClient((_) async => http.Response('error', 503));
    addTearDown(client.close);
    await expectLater(
      TaskRepository(client).fetchTasks(),
      throwsException,
    );
  });
}
```

执行：

```bash
flutter analyze
flutter test test/task_repository_test.dart
```

如果实际项目名称不同，替换测试文件中 `package:flutter_tasks/` 的包名即可。

## 5. 进阶工程建议

一开始用 StatefulWidget 足够；跨页共享登录、缓存和主题时再评估 Riverpod、Provider、Bloc 等状态方案。数据层拆为 repository 能避免 UI 和某个 HTTP 库直接耦合。

实战练习：

1. 为每条记录加入详情页面。
2. 加载失败时模拟 503，确认重试能重新发出请求。
3. 选择列表很大时保持 ListView.builder 惰性构建。
4. 将基地址与数据来源通过构造器注入，支持不同环境。
5. 使用手机屏幕旋转、返回页面等场景检查请求行为。

参考：[Flutter Fetch data](https://docs.flutter.dev/cookbook/networking/fetch-data)、[Networking](https://docs.flutter.dev/data-and-backend/networking)、[Flutter Mock dependencies](https://docs.flutter.dev/cookbook/testing/unit/mocking)、[Understanding constraints](https://docs.flutter.dev/ui/layout/constraints)、[FutureBuilder API](https://api.flutter.dev/flutter/widgets/FutureBuilder-class.html)、[State.didUpdateWidget](https://api.flutter.dev/flutter/widgets/State/didUpdateWidget.html)。
