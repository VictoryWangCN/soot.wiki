In Soot we have added support for reading and writing Dalvik bytecode with Soot. This supports consists of two major modules. One is called [Dexpler](http://dl.acm.org/citation.cfm?doid=2259051.2259056), mainly developed by a group around [Alexandre Bartel](http://www.abartel.net/), and with some enhancements by Ben Bellamy, Eric Bodden as well as Frank Hartmann and Michael Markert. Dexpler converts Dalvik bytecode into Jimple’s three-address code. 

## How to instrument
First grab the latest version of Soot, for instance our [nightly build](https://ssebuild.cased.de/nightly/soot/). Also check out the directory at [https://github.com/Sable/android-platforms](https://github.com/Sable/android-platforms). This directory contains different versions of the Android standard library that Soot requires for resolving types of apps you analyze or instrument.
Next we implement a driver class with a main method into which we stick the following code:

    //prefer Android APK files// -src-prec apk
    Options.v().set_src_prec(Options.src_prec_apk);
    
    //output as APK, too//-f J
    Options.v().set_output_format(Options.output_format_dex);
    
    // resolve the PrintStream and System soot-classes
    Scene.v().addBasicClass("java.io.PrintStream",SootClass.SIGNATURES);
    Scene.v().addBasicClass("java.lang.System",SootClass.SIGNATURES);

The first option instructs Soot to load Android APK files. The second one instructs Soot to produce a Dex/APK file as output. (In theory you could also convert Java into Dex or Dex into Java and so on.) The last two options tell Soot to load two classes which we will require for our instrumentation but which may otherwise not be required by the instrumented APK.

Next we add a Transform to Soot:

    PackManager.v().getPack("jtp").add(new Transform("jtp.myInstrumenter", new BodyTransformer() {
    
    	@Override
    	protected void internalTransform(final Body b, String phaseName, @SuppressWarnings("rawtypes") Map options) {
    		final PatchingChain units = b.getUnits();		
    		//important to use snapshotIterator here
    		for(Iterator iter = units.snapshotIterator(); iter.hasNext();) {
    			final Unit u = iter.next();
    			u.apply(new AbstractStmtSwitch() {
    
    				public void caseInvokeStmt(InvokeStmt stmt) {
    					//code here
    				}
    
    			});
    		}
    	}
    }));