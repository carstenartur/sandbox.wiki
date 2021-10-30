		ASTVisitor astvisitor=new ASTVisitor() {
			@Override
			public boolean visit(MethodInvocation node) {
				return VisitorTest.this.handleMethodInvocation(node,null);
			}
		};
		cunit1.accept(astvisitor);