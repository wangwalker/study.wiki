# SceneDelegate

在iOS13中，增加了SceneDelegate，用来处理应用程序多场景的问题。在之前的版本中，大多数应用都选择了Single View Application，也就是单页应用，这对于iPhone上的应用来说基本足够了。但是随着程序的业务场景越来越复杂，尤其对于iPad应用来说，多场景应用是一个非常合理的需求。在Xcode11中，新建的项目已经默认支持多场景，也因此，工程目录结果相对于之前，有了一些变化。

在Xcode11之前的版本中，