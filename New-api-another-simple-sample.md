# Simple MethodInvocation
## Old way to use visitor

```java
	private boolean handleMethodInvocation(MethodInvocation assignment) {
		System.out.println(assignment);
		return true;
	}

	...
	ASTVisitor astvisitor=new ASTVisitor() {
		@Override
		public boolean visit(MethodInvocation node) {
			return VisitorTest.this.handleMethodInvocation(node);
		}
	};
	cunit1.accept(astvisitor);
```

## New way to use visitor

Central class here is `HelperVisitor`.
Because of some new features the amount of parameters changed.
1. `ReferenceHolder` is a working object to hold information that is needed while visiting the nodes in the tree. You can use it to collect information or to share information.
2. `Set<ASTNode> nodesprocessed` is to make sure that processing (changing) a node is not done twice. For cleanups/quickfixes you should not apply two different cleanups at the same time to the same node. This datastructure is responsible to remember a node has already got a change and is not processed twice.

```java
	private boolean handleMethodInvocation(MethodInvocation assignment, ReferenceHolder<String,NodeFound> holder) {
		System.out.println(assignment);
		return true;
	}
	
	...
	Set<ASTNode> nodesprocessed = null;
	HelperVisitor<ReferenceHolder<String,NodeFound>,String,NodeFound> hv = new HelperVisitor<>(nodesprocessed, new ReferenceHolder<>());
	hv.addMethodInvocation(this::handleMethodInvocation);
	hv.build(cunit1);
```

# MethodInvocation on method with given name "add"
## Old way to use visitor

```java
	private boolean handleMethodInvocation(MethodInvocation assignment) {
		System.out.println(assignment);
		return true;
	}

	...
	String name ="add";
	ASTVisitor astvisitor=new ASTVisitor() {
		@Override
		public boolean visit(MethodInvocation node) {
			if(!node.getName().getIdentifier().equals(name))
				return true;
			return VisitorTest.this.handleMethodInvocation(node);
		}
	};
	cunit1.accept(astvisitor);
```

## New way to use visitor

Central class here is `HelperVisitor`.
Because of some new features the amount of parameters changed.
1. `ReferenceHolder` is a working object to hold information that is needed while visiting the nodes in the tree. You can use it to collect information or to share information.
2. `Set<ASTNode> nodesprocessed` is to make sure that processing (changing) a node is not done twice. For cleanups/quickfixes you should not apply two different cleanups at the same time to the same node. This datastructure is responsible to remember a node has already got a change and is not processed twice.
3. When adding the method reference we can give parameter for method name "add"

```java
	private boolean handleMethodInvocation(MethodInvocation assignment, ReferenceHolder<String,NodeFound> holder) {
		System.out.println(assignment);
		return true;
	}
	
	...
	Set<ASTNode> nodesprocessed = null;
	HelperVisitor<ReferenceHolder<String,NodeFound>,String,NodeFound> hv = new HelperVisitor<>(nodesprocessed, new ReferenceHolder<>());
	hv.addMethodInvocation("add", this::handleMethodInvocation);
	hv.build(cunit1);
```

# MethodInvocation on method with given name "add" - run two handlers explicitly
## Old way to use visitor

This code is not really the same as what is shown in the sample for the new way. It is here just to illustrate that code gets more complex without the new api. To be the same it needs even more code.

```java
	private boolean handleMethodInvocation(MethodInvocation assignment) {
		System.out.println(assignment);
		return true;
	}

	...
	String name ="add";
	ASTVisitor astvisitor=new ASTVisitor() {
		@Override
		public boolean visit(MethodInvocation node) {
			if(!node.getName().getIdentifier().equals(name))
				return true;
			return VisitorTest.this.handleMethodInvocation(node,null);
		}
	};
	ASTVisitor astvisitor2=new ASTVisitor() {
		@Override
		public boolean visit(MethodInvocation node) {
			if(!node.getName().getIdentifier().equals(name))
				return true;
			return true;
		}
	};
	cunit1.accept(astvisitor);
	cunit1.accept(astvisitor2);
```

## New way to use visitor

Central class here is `HelperVisitor`.
Because of some new features the amount of parameters changed.
1. `ReferenceHolder` is a working object to hold information that is needed while visiting the nodes in the tree. You can use it to collect information or to share information.
2. `Set<ASTNode> nodesprocessed` is to make sure that processing (changing) a node is not done twice. For cleanups/quickfixes you should not apply two different cleanups at the same time to the same node. This datastructure is responsible to remember a node has already got a change and is not processed twice.
3. When adding the method reference we can give parameter for method name "add"

```java
	private boolean handleMethodInvocation(MethodInvocation assignment, ReferenceHolder<String,NodeFound> holder) {
		System.out.println(assignment);
		return true;
	}
	
	...
	Set<ASTNode> nodesprocessed = null;
	HelperVisitor<ReferenceHolder<String,NodeFound>,String,NodeFound> hv = new HelperVisitor<>(nodesprocessed, new ReferenceHolder<>());
	BiPredicate<MethodInvocation, ReferenceHolder<String, NodeFound>> bs = this::handleMethodInvocation; // First Handler
	BiPredicate<MethodInvocation, ReferenceHolder<String, NodeFound>> after = (mi,rh)->{ // Second Handler
		return true;
	};
	BiPredicate<MethodInvocation, ReferenceHolder<String, NodeFound>> bs2= bs.or(after); // Combine Handlers
	hv.addMethodInvocation("add", bs2);
	hv.build(cunit1);
```