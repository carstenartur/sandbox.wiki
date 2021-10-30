# Count all nodes and give out a list of number of occurences

Central class here is `HelperVisitor`.
Because of some new features the amount of parameters changed.
1. `ReferenceHolder` is a working object to hold information that is needed while visiting the nodes in the tree. You can use it to collect information or to share information.
2. `Set<ASTNode> nodesprocessed` is to make sure that processing (changing) a node is not done twice. For cleanups/quickfixes you should not apply two different cleanups at the same time to the same node. This datastructure is responsible to remember a node has already got a change and is not processed twice.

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
