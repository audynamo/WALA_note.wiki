1. 
>    cache = new AnalysisCacheImpl(); -> this(new DefaultIRFactory()) IRFactory<IMethod>
2. 
>    scope = AnalysisScopeReader.readJavaScope(TestConstants.WALA_TESTDATA, (new FileProvider()).getFile(CallGraphTestUtil.REGRESSION_EXCLUSIONS), NullPointerExceptionInterTest.class.getClassLoader());
3. ClassLoaderFactory factory = new ClassLoaderFactoryImpl(scope.getExclusions());
4. cha = ClassHierarchyFactory.make(scope, factory);
5. Iterable<Entrypoint> entrypoints = com.ibm.wala.ipa.callgraph.impl.Util.makeMainEntrypoints(scope, cha, "Lcfg/exc/inter/CallFieldAccess");

6. AnalysisOptions options = new AnalysisOptions(scope, entrypoints);

7. CallGraphBuilder builder = Util.makeNCFABuilder(1, options, cache, cha, scope);
8. cg = builder.makeCallGraph(options, null);

9. MethodReference mr = StringStuff.makeMethodReference("cfg.exc.inter.CallFieldAccess.callIfException()Lcfg/exc/intra/B");

10. InterprocAnalysisResult<SSAInstruction, IExplodedBasicBlock> interExplodedCFG =    NullPointerAnalysis.computeInterprocAnalysis(cg, new NullProgressMonitor());

10.1 NullPointerAnalysis computeInterprocAnalysis(TypeReference[] ignoredExceptions, CallGraph cg, MethodState defaultExceptionMethodState, IProgressMonitor progress, boolean optHasExceptions) throws WalaException, UnsoundGraphException, CancelException {
    InterprocNullPointerAnalysis inpa = InterprocNullPointerAnalysis.compute(ignoredExceptions, cg, defaultExceptionMethodState, progress, optHasExceptions);
    return inpa.getResult();
}
10.1.1 InterprocNullPointerAnalysis.compute():
|-> new InterprocNullPointerAnalysis(ignoredExceptions, defaultMethodState, optHasExceptions);
|-> this.cgFiltered = computeFilteredCallgraph(cg);
     |-> HashSet<Atom> filterSet = new HashSet();
     |-> Atom worldClinit = Atom.findOrCreateAsciiAtom("fakeWorldClinit");
     |-> filterSet.add(worldClinit);
     |-> filterSet.add(MethodReference.initAtom);
    |->InterprocNullPointerAnalysis.CallGraphFilter filter = new InterprocNullPointerAnalysis.CallGraphFilter(filterSet, (InterprocNullPointerAnalysis.CallGraphFilter)null);
     |-> return filter.filter(cg); filter: <init>, <fakeWorldCInit>

|-> CGNode firstNode = (CGNode)this.cgFiltered.getNode(0);
|-> this.findAndInjectInvokes(firstNode, new ParameterState(), new HashSet(), progress);