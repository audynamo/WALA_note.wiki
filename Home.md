1. 初始化CHA
```java
    scope = AnalysisScopeReader.readJavaScope(TestConstants.WALA_TESTDATA,
        (new FileProvider()).getFile(CallGraphTestUtil.REGRESSION_EXCLUSIONS), NullPointerExceptionInterTest.class.getClassLoader());
    ClassLoaderFactory factory = new ClassLoaderFactoryImpl(scope.getExclusions());
    try {
      cha = ClassHierarchyFactory.make(scope, factory);
      Iterable<Entrypoint> entrypoints = com.ibm.wala.ipa.callgraph.impl.Util.makeMainEntrypoints(scope, cha, "Lcfg/exc/inter/CallFieldAccess");
      AnalysisOptions options = new AnalysisOptions(scope, entrypoints);
      
      CallGraphBuilder builder = Util.makeNCFABuilder(1, options, cache, cha, scope);
      cg = builder.makeCallGraph(options, null);
    } catch (ClassHierarchyException e) {
      throw new Exception(e);
    }
```
2. 初始化NullPointerAnalysis
```java
    MethodReference mr = StringStuff.makeMethodReference("cfg.exc.inter.CallFieldAccess.callIfException()Lcfg/exc/intra/B");
    InterprocAnalysisResult<SSAInstruction, IExplodedBasicBlock> interExplodedCFG = 
        NullPointerAnalysis.computeInterprocAnalysis(cg, new NullProgressMonitor());
```
3. 在computeInterprocAnalysis中
```java
    InterprocNullPointerAnalysis inpa = InterprocNullPointerAnalysis.compute(ignoredExceptions, cg, defaultExceptionMethodState, progress, optHasExceptions);
    return inpa.getResult();
```
4. 然后进入compute,初始化后调用run
```java
    InterprocNullPointerAnalysis inpa = new InterprocNullPointerAnalysis(ignoredExceptions, defaultMethodState, optHasExceptions);
    inpa.run(cg, progress);
```
5. 在run方法中：
```java
    this.cgFiltered = computeFilteredCallgraph(cg);
    CGNode firstNode = (CGNode)this.cgFiltered.getNode(0);
    this.findAndInjectInvokes(firstNode, new ParameterState(), new HashSet(), progress);
```
6. computeFilteredCallgraph中通过filterSet(\<init\>, fakeWorldClinit)调用filter将callgraph具有相同名字的方法排除出去
```java
    HashSet<Atom> filterSet = new HashSet();
    Atom worldClinit = Atom.findOrCreateAsciiAtom("fakeWorldClinit");
    filterSet.add(worldClinit);
    filterSet.add(MethodReference.initAtom);
    InterprocNullPointerAnalysis.CallGraphFilter filter = new InterprocNullPointerAnalysis.CallGraphFilter(filterSet, (InterprocNullPointerAnalysis.CallGraphFilter)null);
    return filter.filter(cg);
```
7. filter方法实现
```java 
    HashSet<CGNode> nodes = new HashSet();
    Iterator var4 = fullCG.iterator();
    while(var4.hasNext()) {
       CGNode n = (CGNode)var4.next();
       nodes.add(n);
    }
    HashSet<CGNode> nodesToRemove = new HashSet();
    Iterator var5 = nodes.iterator();
    while(var5.hasNext()) {
        CGNode node = (CGNode)var5.next();
        Iterator var7 = this.filter.iterator();
        while(var7.hasNext()) {
             Atom method = (Atom)var7.next();
             if(node.getMethod().getName().equals(method)) {
                nodesToRemove.add(node);
             }
         }
     }
     nodes.removeAll(nodesToRemove);
     HashSet<CGNode> partialRoots = new HashSet();
     partialRoots.add(fullCG.getFakeRootNode()); // fakeRootNode: Node: synthetic < Primordial, Lcom/ibm/wala/FakeRootClass, fakeRootMethod()V > Context: Everywhere
     PartialCallGraph partialCG1 = PartialCallGraph.make(fullCG, partialRoots, nodes);
     PartialCallGraph partialCG2 = PartialCallGraph.make(partialCG1, partialRoots);
     return partialCG2;
```
8. 回到5.的方法run,进入findAndInjectInvokes
```java
    this.cgFiltered = computeFilteredCallgraph(cg);
    CGNode firstNode = (CGNode)this.cgFiltered.getNode(0);//Node: synthetic < Primordial, Lcom/ibm/wala/FakeRootClass, fakeRootMethod()V > Context: Everywhere
    this.findAndInjectInvokes(firstNode, new ParameterState(), new HashSet(), progress);
```
9. findAndInjectInvokes方法
```java
    assert paramState != null;
    if(!visited.contains(startNode)) {
        visited.add(startNode);
        MonitorUtil.throwExceptionIfCanceled(progress);
        Map<CGNode, Map<SSAAbstractInvokeInstruction, ParameterState>> firstPass = this.analysisFirstPass(startNode, paramState, progress);
        Iterator var7 = firstPass.entrySet().iterator();
        while(var7.hasNext()) {
            Entry<CGNode, Map<SSAAbstractInvokeInstruction, ParameterState>> nodeEntry = (Entry)var7.next();
            MonitorUtil.throwExceptionIfCanceled(progress);
            CGNode node = (CGNode)nodeEntry.getKey();
            Map<SSAAbstractInvokeInstruction, ParameterState> invokes = (Map)nodeEntry.getValue();
            Iterator var11 = invokes.entrySet().iterator();
            while(var11.hasNext()) {
                Entry<SSAAbstractInvokeInstruction, ParameterState> instructionEntry = (Entry)var11.next();
                this.findAndInjectInvokes(node, (ParameterState)instructionEntry.getValue(), visited, progress);
            }
        }
        MonitorUtil.throwExceptionIfCanceled(progress);
        this.analysisSecondPass(startNode, paramState, progress);
    }
```
10. analysisSecondPass
```java
        IR ir = startNode.getIR();
        if(!AnalysisUtil.isFakeRoot(startNode) && ir != null && !ir.isEmptyIR()) {
            MethodState ims = new InterprocMethodState(startNode, this.cgFiltered, this.states);
            MethodState mState = this.defaultMethodState != null?new DelegatingMethodState(this.defaultMethodState, ims):ims;
            ExceptionPruningAnalysis<SSAInstruction, IExplodedBasicBlock> intra2 = NullPointerAnalysis.createIntraproceduralExplodedCFGAnalysis(this.ignoredExceptions, ir, paramState, (MethodState)mState, this.optHasExceptions);
            int deletedEdges2 = intra2.compute(progress);
            ControlFlowGraph<SSAInstruction, IExplodedBasicBlock> cfg2 = intra2.getCFG();
            IntraprocAnalysisState singleState1 = (IntraprocAnalysisState)this.states.get(startNode);
            int deletedEdges1 = singleState1.compute(progress);
            IntraprocAnalysisState singleState2 = new IntraprocAnalysisState(intra2, startNode, cfg2, deletedEdges2 + deletedEdges1);
            singleState2.setHasExceptions(intra2.hasExceptions());
            this.states.put(startNode, singleState2);
        }
```