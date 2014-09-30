One frequent question that comes up on the Soot mailing list is when to run a particular analysis in Soot. Soot’s execution is divided in a set of different **packs** and each pack contains different **phases**. Therefore the question could be rephrased as _“In which pack do I have to run my analysis or transformation?”_. This tutorial tries to help you answer this question.

## Phase options

Soot supports hundreds of very fine grained options that allow you to tune all the analyses and optimizations to your needs, directly from the command line.

The general format of these command line options is `-p PHASE OPT:VAL`. A complete document of all phase options is available [here](https://github.com/Sable/soot/wiki/Tutorials). For instance, let’s say that we want to preserve the names of local variables (if possible) when performing an analysis within Soot. Then we can add the command line option `-p jb use-original-names:true`. A shortcut is `-p jb use-original-names`, where the true is implicitly assumed.

## jb: Jimple Body Creation

![](images/sootphases.png)

The diagram above shows you the different packs that exist in Soot. First, Soot applies the `jb` pack to every single method body, or in other terms to every method that has a body. Native methods such as `System.currentTimeMillis()` have no body. The `jb` pack is fixed and it is concerned with the creation of the Jimple representation. It cannot be changed!

## Whole-program packs

Then Soot next applies four whole-program packs

1. [`cg`](http://www.sable.mcgill.ca/soot/tutorial/phase/phase.html#SECTION00040000000000000000), the call graph pack,
2. [`wjtp`](http://www.sable.mcgill.ca/soot/tutorial/phase/phase.html#SECTION00070000000000000000), the whole-jimple transformation pack,
3. [`wjop`](http://www.sable.mcgill.ca/soot/tutorial/phase/phase.html#SECTION00080000000000000000), the whole-jimple optimization pack, and
4. [`wjap`](http://www.sable.mcgill.ca/soot/tutorial/phase/phase.html#SECTION00090000000000000000), the whole-jimple annotation pack.

All of these packs can be changed, and in particular one can add `[SceneTransformers](http://www.sable.mcgill.ca/soot/doc/soot/SceneTransformer.html)` to these packs that conduct a whole-program analysis. A SceneTransformer accesses the program through the `[Scene](http://www.sable.mcgill.ca/soot/doc/soot/Scene.html)` in order to analyze and transform the program. This code snippet here adds a dummy transformer to the `wjtp` pack:

    public static void main(String[] args) {
      PackManager.v().getPack("wjtp").add(
          new Transform("wjtp.myTransform", new SceneTransformer() {
            protected void internalTransform(String phaseName,
                Map options) {
              System.err.println(Scene.v().getApplicationClasses());
            }
          }));
      soot.Main.main(args);
    } 

**Note:** Whole-program packs are not enabled by default. You have to state the `-w` option on Soot’s command line to enable them. 

## Jimple packs `jtb`, `jop`, `jap`

Similar to Soot’s whole-program packs, Soot then applies –again to each body– a sequence of three packs:

1. [`jtp`](http://www.sable.mcgill.ca/soot/tutorial/phase/phase.html#SECTION000130000000000000000), the jimple transformation pack,
2. [`jop`](http://www.sable.mcgill.ca/soot/tutorial/phase/phase.html#SECTION000140000000000000000), the jimple optimization pack, and
3. [`jap`](http://www.sable.mcgill.ca/soot/tutorial/phase/phase.html#SECTION000150000000000000000), the jimple annotation pack.

`jtp` is empty and enabled by default. This is usually where you want to place your intra-procedural analyses.

`jop` comes pre-equipped with a set of Jimple optimizations. It is disabled by default and can be enabled by using Soot’s `-o` command line option, or by using the switch `–p jop enabled`.

`jap` is the annotation pack for Jimple. Here, annotations are added to each Jimple body that let you or others or a JVM assess the results of the optimizations. By default, this pack is enabled but all default phases in the pack are disabled. Hence, if you add your own analysis to this pack it will automatically be enabled by default.

The following code snippet enabled the null pointer tagger and registers a new `[BodyTransformer](http://www.sable.mcgill.ca/soot/doc/soot/BodyTransformer.html)` which prints out tags for each statement in every method:

    public static void main(String[] args) {
      PackManager.v().getPack("jap").add(
          new Transform("jap.myTransform", new BodyTransformer() {
    
            protected void internalTransform(Body body, String phase, Map options) {
              for (Unit u : body.getUnits()) {
                System.out.println(u.getTags());
              }
            }
          }));
      Options.v().set_verbose(true);
      PhaseOptions.v().setPhaseOption("jap.npc", "on");
      soot.Main.main(args);
    }

**Note:** Every Transform added to a (non-whole) Jimple pack must be a `BodyTransformer`.

## Packs `bb` and `tag`

As the diagram at the top shows, Soot next applied the packs `bb` and `tag` to each body. The `bb` pack converts the (optimized and tagged) Jimple bodies into Baf bodies. Baf is Soot’s stack based intermediate representation from which Soot creates bytecode. The `tag` pack last but not least aggregates certain tags. For instance, if multiple Jimple (or Baf) statements share the same line number tag then Soot will retain this tag only on the first instruction that carries this tag, to gain uniqueness.

##The Dava body pack `db`

Since a little more than a year, Soot has an additional pack, `db`, not shown on the slide at the top. Its sole use is to enable or disable certain transformations when decompiling code into java using the `–f dava` command line option. It contains no actual transforms, and nothing should be added to it.

## Which packs are enabled when?

One other big point confusion is always which packs are enabled when. The following document explains all the settings in question and their defaults.

* [Soot command line](https://ssebuild.cased.de/nightly/soot/doc/soot_options.htm) (watch out for the `–W` and `–O` options)
`–O` will enable the packs bop, gop, jop and sop (i.e. sets e.g. `–p jop enabled:true`), `–W` enables `wjop` and `wsop`

This document now also describes every single phase in every pack and its settings.