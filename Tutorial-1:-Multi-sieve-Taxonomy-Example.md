The first tutorial will describe how to create a multi-parent [WordNet](http://wordnetweb.princeton.edu/perl/webwn) taxonomy of actions. To do so, we use Word Sense Disambiguation on the action names. The finished code for the tutorial can be found in [the examples folder](https://github.com/GAIA-GMU/Automated-Semantic-Environment-Generation/blob/master/Examples/Mutli-Sieve%20Example.py).

The first few lines are our python imports. We bring in HierarchyGeneration, which contains the code to create WordNet based hierarchies. We also import sys for reading in the data file. Add these two lines to your code:
```
#Remember python path consistancy when running this example
from OntologyGeneration import HierarchyGeneration
import sys
```
Next, we create a couple of print functions that allow us to print out the created hierarchy. Our generation algorithm will create a forest of rooted, single parent taxonomies. We use Breadth First Search to read through and label all the parents. Add these two functions to your code:
```
##A function to print out the taxonomy in a BFS manner by telling us which parents the node has
#@param forest is the root nodes in our taxonomy
def printBFS(forest):
    queue = [i for i in forest]
    while len(queue) > 0:
        item = queue.pop(0)
        print str(item.getSynSet()),
        if item.getParent() is not None:
            if isinstance(item.getParent(),list): 
                print ",".join([str(i) for i in item.getParent()])
            else:
                print str(item.getParent().getSynSet())
        else:
            print ""
        if item.getChildren() is not None:
            queue.extend(item.getChildren())


##Prints the answers from Hierarchy Generation
#@param answers A dictionary of word->predicted word net nodes which may either be a single node, false, or a list of nodes
def printAnswers(answers):
    for ans in answers:
        if answers[ans] is not None and answers[ans] is not False:
            if isinstance(answers[ans],list):
                print str(ans)+":"+",".join([str(i.getSynSet()) for i in answers[ans]])
            else:
                print str(ans)+":"+str(answers[ans].getSynSet())
        else:
            print str(ans)+":False"
```
Finally, we will start to fill in the main section of code. First, we determine if we are creating an action hierarchy (Balint and Allbeck 15) or Object Hierarchy (Pelkey and Allbeck 14). We also read in the data file, and parse it into a dictionary, as well as read in our cutoff value. Please add the following lines below:
```
#This tests out the generation methods
if sys.argv[1] == "actions":
   generators=HierarchyGeneration.generateVerbSynsets
else:
   generators=HierarchyGeneration.generatePhysicalSynsets
lines=open(sys.argv[2],'r').readlines() #Here we expect the input to be a list of words:descriptor,descriptor
ambigious_words=HierarchyGeneration.parseList(lines) #From this, creates a dictionary of word =>[descriptors]
cutoff_value = float(sys.argv[3]) #Our alpha value
```
Next, we run the hierarchy synset resolver on our dictionary. The method we use in multi-sieve, which means we will be using one or more resolving strategies, stopping once we find a synset that is above the alpha cutoff value. We also turn off hand-clustering, meaning the user won't be prompted for help if the system cannot find a matching synset. By setting multi-parent = true, the system will create a DAG using all synsets that are above the threshold. 
```
#This tests out the hueristics and method
res = HierarchyGeneration.SynsetResolver(ambigious_words,method = "multi-sieve", #Mutlisieve method of Balint and Allbeck 2015
                                             hand_cluster = False, #If we do not find a synset, do not ask the user for help
                                             alpha = cutoff_value, 
                                             multi_parent=True)    #If multiple synsets are above the value, we keep all of them (DAG instead of tree)
```
After we set up the synset resolver, we need strategies for it to try. We use the three strategies used in Balint and Allbeck 15, resolving based on synset information, on definition comparison (Lesk's algorithm) and on Wu-Palmer similarity. The second argument in each strategy is how the system should compare actions. There are three types of strategies: independent, dependent, and dependent-repeat. Independent considers each possible action independently. Dependent metrics consider all actions at once, once. Dependent-repeat considers all actions, and continues to run the metric until there is no change (addition of found synsets). 
```
    methods=[(HierarchyGeneration.synsetResolve,'independent'),     #Performs resolution on the properties of the synset (synonyms and such). Single pass and don't care about the other elements
             (HierarchyGeneration.definitionResolve,'independent'), #Performs resoultion on the definition of the candidates. Single pass as well
             (HierarchyGeneration.pathResolve,'dependent-repeat')]  #Wu-palmer similarity to build up the synsets. Continues on all synsets until there is no change in the list
```
Finally, we run the solver and get our answers. We print them out and build a forest based on them, which is then also printed.
```
    res.resolveSynsets(generators,methods)
    answers = res.getAnswers()
    printAnswers(answers)
    forest = res.buildWordNetForest()
    printBFS(forest)
```