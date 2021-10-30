# Count all nodes and give out a list of number of occurences

Central class here is `HelperVisitor`.
Because of some new features the amount of parameters changed.
1. `ReferenceHolder` is a working object to hold information that is needed while visiting the nodes in the tree. You can use it to collect information or to share information.
2. `Set<ASTNode> nodesprocessed` is to make sure that processing (changing) a node is not done twice. For cleanups/quickfixes you should not apply two different cleanups at the same time to the same node. This datastructure is responsible to remember a node has already got a change and is not processed twice.

## Using visit and visitend

```java
	Set<ASTNode> nodesprocessed = null;
	ReferenceHolder<VisitorEnum, Integer> dataholder = new ReferenceHolder<>();
	HelperVisitor<ReferenceHolder<VisitorEnum,Integer>,VisitorEnum,Integer> hv = new HelperVisitor<>(nodesprocessed, dataholder);
	VisitorEnum.stream().forEach(ve -> {
		hv.add(ve, (node, holder) -> {
			holder.merge(VisitorEnum.fromNode(node), 1, Integer::sum);
			return true;
		});
	});
	VisitorEnum.stream().forEach(ve -> {
		hv.addEnd(ve, (node, holder) -> {
			holder.merge(VisitorEnum.fromNode(node), 1, Integer::sum);
		});
	});
	hv.build(cunit1);
	for(VisitorEnum ve: dataholder.keySet()) {
		System.out.println(dataholder.get(ve)+"\t"+ve.name());
	}
```

The code given writes a list to sysout which the amount of occurence of each kind of node like this

	2	VariableDeclarationFragment
	8	ExpressionStatement
	2	TypeDeclaration
	4	SingleVariableDeclaration
	8	MethodInvocation
	10	QualifiedName
	2	MethodDeclaration
	2	ImportDeclaration
	58	SimpleName
	2	PrimitiveType
	2	VariableDeclarationStatement
	2	ParameterizedType
	4	Modifier
	4	Block
	2	NullLiteral
	2	EnhancedForStatement
	8	SimpleType
	2	CompilationUnit
	2	PackageDeclaration

## Only using visit

```java
	private void countVisits(ASTNode node, ReferenceHolder<VisitorEnum, Integer> holder) {
		holder.merge(VisitorEnum.fromNode(node), 1, Integer::sum);
	}

	ReferenceHolder<VisitorEnum, Integer> dataholder = new ReferenceHolder<>();
	HelperVisitor.callVisitor(cunit1, EnumSet.allOf(VisitorEnum.class), dataholder,null, this::countVisits);

	/**
	 * Presenting result
	 */
	dataholder.entrySet().stream().forEach(entry->{
		System.out.println(entry.getValue()+"\t"+entry.getKey().name());
	});
```

The code given writes a list to sysout which the amount of occurence of each kind of node like this

	1	VariableDeclarationStatement
	4	SimpleType
	1	NullLiteral
	1	MethodDeclaration
	1	PrimitiveType
	1	EnhancedForStatement
	2	SingleVariableDeclaration
	1	VariableDeclarationFragment
	2	Block
	1	CompilationUnit
	1	ImportDeclaration
	1	PackageDeclaration
	4	MethodInvocation
	5	QualifiedName
	2	Modifier
	29	SimpleName
	1	TypeDeclaration
	4	ExpressionStatement
	1	ParameterizedType

# Collect information about nodes and present it

Central class here is `HelperVisitor`.
Because of some new features the amount of parameters changed.
1. `ReferenceHolder` is a working object to hold information that is needed while visiting the nodes in the tree. You can use it to collect information or to share information.
2. `Set<ASTNode> nodesprocessed` is to make sure that processing (changing) a node is not done twice. For cleanups/quickfixes you should not apply two different cleanups at the same time to the same node. This datastructure is responsible to remember a node has already got a change and is not processed twice.

## Using visit and visitend

```java
	ReferenceHolder<ASTNode, Integer> dataholder = new ReferenceHolder<>();
	HelperVisitor.callVisitor(cunit1,EnumSet.of(
		VisitorEnum.SingleVariableDeclaration,
		VisitorEnum.VariableDeclarationExpression,
		VisitorEnum.VariableDeclarationStatement,
		VisitorEnum.VariableDeclarationFragment), dataholder,null, (node,holder)->{
			holder.put(node, node.getStartPosition());
	});

	/**
	 * Presenting result
	 */
	dataholder.entrySet().stream().forEach(entry->{
		System.out.println(entry.getKey()+"\t"+entry.getValue()+"\t"+ASTNode.nodeClassForType(entry.getKey().getNodeType()));
	});
```

The code given writes a list to sysout. The first column is the node and the second the character position.

`
Collection<String> arr	78	class org.eclipse.jdt.core.dom.SingleVariableDeclaration
Collection coll=null;
	106	class org.eclipse.jdt.core.dom.VariableDeclarationStatement
String var	137	class org.eclipse.jdt.core.dom.SingleVariableDeclaration
coll=null	117	class org.eclipse.jdt.core.dom.VariableDeclarationFragment
`
# Modify search while searching

```java
	Set<ASTNode> nodesprocessed = null;
	HelperVisitor<ReferenceHolder<String,NodeFound>,String,NodeFound> hv = new HelperVisitor<>(nodesprocessed, new ReferenceHolder<>());
	hv.addMethodInvocation("println",(node, holder) -> {
		System.out.println("Start "+node.getNodeType() + " :" + node);
		return true;
	});
	hv.addMethodInvocation((node, holder) -> {
		System.out.println("End "+node.getNodeType() + " :" + node);
		holder.getHelperVisitor().removeVisitor(VisitorEnum.MethodInvocation);
	});
	hv.build(cunit1);
```

# Use fluent style for visiting with `ASTProcessor`

Here we search for all variable declarations with type `Iterator`. 

```java
	ReferenceHolder<String, Object> dataholder = new ReferenceHolder<>();
	ASTProcessor<ReferenceHolder<String, Object>,String,Object> astp=new ASTProcessor<>(dataholder, null);
	astp.callVariableDeclarationStatementVisitor(Iterator.class,(node,holder) -> {
		holder.put("init", node);
		List<String> computeVarName = computeVarName((VariableDeclarationStatement)node);
		holder.put("initvarname", computeVarName.get(0));
		System.out.println("init "+node.getNodeType() + " :" + node);
		return true;
	}).build(cunit2);
```

# More complex sample of fluent style for visiting with `ASTProcessor`

Here we search for all variable declarations with type `Iterator`.

The following points are important to understand the code
1. the third parameter of the method `callVariableDeclarationStatementVisitor` is providing a `Function` to navigate from the found node to another node. This way you can change the node the next fluent call is starting on. You can leave it out. In that case it is just starting with implicit visitor of next fluent call on the found node itself.
2. the first parameter of the method `callMethodInvocationVisitor` allows to specify the method name to consider in the method visit. Without it you would have to determine the method in your handler lambda expression.
3. all fluent calls are creating a visitor that runs on all nodes below starting with the node from the fluent call before in the usual way.

```java
	ReferenceHolder<String, Object> dataholder = new ReferenceHolder<>();
	ASTProcessor<ReferenceHolder<String, Object>, String, Object> astp=new ASTProcessor<>(dataholder, null);
	astp.callVariableDeclarationStatementVisitor(Iterator.class,(node,holder) -> {
		/**
		 * This lambda expression is called for all VariableDeclarationStatement of type Iterator
		 */
		holder.put("init", node);
		List<String> computeVarName = computeVarName((VariableDeclarationStatement)node);
		holder.put("initvarname", computeVarName.get(0));
		return true;
	},s -> s.getParent()).callWhileStatementVisitor((node,holder) -> {
		/**
		 * This lambda expression is called for all WhileStatements below the parent of each VariableDeclarationStatement
		 */
		holder.put("while", node);
		String name = computeNextVarname((WhileStatement)node);
		holder.put("whilevarname", name);
		return true;
	}, s -> ((WhileStatement)s).getBody()).callMethodInvocationVisitor("next",(node,holder) -> {
		/**
		 * This lambda expression is called for all MethodInvocations "next()" in each Body of WhileStatements found above
		 */
		String name=(String) holder.get("initvarname");
		Expression element2 = ((MethodInvocation)node).getExpression();
		SimpleName sn= ASTNodes.as(element2, SimpleName.class);
		if (sn !=null) {
			String identifier = sn.getIdentifier();
			if(!name.equals(identifier))
				return true;
			if(name.equals(holder.get("whilevarname"))) {
				System.out.println("=====================");
				System.out.println("iterator: "+holder.get("init").toString().trim());
				System.out.println("while: "+holder.get("while").toString().trim());
				System.out.println("next: "+node.toString().trim());
			}
		}
		return true;
	}).build(cunit2);
```

In this case we find all 
1. "next" method calls
2. following a "while" 
3. following a variable declaration statement of type `Iterator`
in the given code. So with one call you extract all while loops running on `Iterator`.