# Getting Started
## Building DTFObjects

After building the source and importing the .dll into your project, the first thing you have to do is build DTFObjects. DTFObjects are the handle necessary to interact with the object's states on the timeline. DTFObjects could represent actual, physical objects, or just abstract concepts. Anything that has a discrete progression of states over time.

So what are discrete states? By discrete, I mean that there's a short, finite amount of them. For example, DTFObjects don't work well representing things like temperature, humidity, and other raw numerical values, but could instead represent particular weather states, such as "rainy," "sunny," "cloudy," etc.

Inheriting from DTFObject is only part of it however. You also need to use some built in Attributes on the object class, as well on it's static fields that represent the possible positions. Let's start with a simple example.

Let's say I wanted to create a DTFObject for a person. A person in this example will have 5 states. Pre-Existence, Birth, Life, Death, and Deceased. In the grand scheme of things, a person spends most of their existence in the universe pre-existing or deceased, and a small sliver of time being alive, between birth and death (you're welcome for that uncomfortable existentialism). We can represent this using a crappy MSPaint drawing of a directed graph:

![Person Directed Graph](https://i.imgur.com/WnS2BsE.png)

Each node represents a single state. The arrows represent the possible transitions that state could make moving forward through time, and the numbers represent the amount of time that that state exists before it must transition to one of it's following states. The amount of 1 unit of time is arbitrary in this framework, but in this case It represents 1 day. So the person is considered being "born" for 1 day, followed by 60 years of life, followed by 1 day where they are considered dying. Pre-Existence and Deceased are both one day because they can transition into themselves anyway. Drawing a directed graph like this can help fix common errors. All graphs must have the following properties:

1. Every node must have at least 1 node it transitions from and 1 node it transitions to. This can include itself.
2. All of the nodes that any particular node can transition to and from must have the same length
2. The graph as a whole must have identifiable Initial and Terminal sets, for every node on the graph.

That last rule just means that if you were to progress forward or backward through the graph from any node, you would eventually end up in a position or set of positions that doesn't change.

From there we can start making the class:

```
    [DTFObjectDefinition(5)]
    public class Person : DTFObject {
        //...
    }
```

In addition to inheriting from DTFObject, you also need to use the DTFObjectDefinition attribute. This attribute takes 1 argument representing the number of discrete states the object can be in. This lets the framework know how many bits to allocate for each Position that represents a state for this type of object.

After that, we must define the possible states. This must be done using **static readonly** fields.

```
        [Position(1, 1, 2)]
        public static readonly Position PreExistent = Position.Alloc<Person>(1);
        
        [Position(1, 3)]
        public static readonly Position Birth =       Position.Alloc<Person>(2);
        
        [Position(21900, 4)]
        public static readonly Position Life =        Position.Alloc<Person>(3);
        
        [Position(1, 5)]
        public static readonly Position Death =       Position.Alloc<Person>(4);
        
        [Position(1, 5)]
        public static readonly Position Deceased =    Position.Alloc<Person>(5);

```

The Position Attribute constructor takes 1 argument representing the length, and a following series of arguments representing the various states the Position can transition to, represented by numbers indicating the "bit index" that state is internally represented as. A position object is created with a type parameter representing the type of the class this represents, and the bit index of the state it encodes.

While this code works just fine, using raw bit indeces makes this code hard to read, and difficult to debug. It is recommended to use an enum to encode the bit indeces. Here is the same definition rewritten using an enum:

```
        [Position(1, (int) State.Pre, (int) State.Birth)]
        public static readonly Position PreExistent = Position.Alloc<Person>((int) State.Pre);
        
        [Position(1, (int) State.Life)]
        public static readonly Position Birth =       Position.Alloc<Person>((int) State.Birth);
        
        [Position(21900, (int) State.Death)]
        public static readonly Position Life =        Position.Alloc<Person>((int) State.Life);
        
        [Position(1, (int) State.Deceased)]
        public static readonly Position Death =       Position.Alloc<Person>((int) State.Death);
        
        [Position(1, (int) State.Deceased)]
        public static readonly Position Deceased =    Position.Alloc<Person>((int) State.Deceased);
        
        public enum State{
            Pre,
            Birth,
            Life,
            Death,
            Deceased
        }
```

Much better. Other than a blank constructor that calls the base constructor, that's all thats needed to make this object.



## Working with the Timeline

Now that we have an object definition to work with, we can experiment with the timeline. First, we need to create the Multiverse

```
    var mVerse = new Multiverse(true);
```

A multiverse represents the entirety of every universe that exists and every object in existence. A multiverse is instantiated with 1 base universe. The multiverse constructor takes a boolean whether or not we want to validate the timeline every time we perform operations. It's possible to create DTFObjects with states that specify lateral object's states that can be impossible to resolve, and finding these errors early on is helpful. We go into further detail on this in a bit, but it's recommended to leave validation on while testing new states.

Now that we created our multiverse, we can create an instance of our object, a person, with it. Let's call him Schrodinger.

```
    var schrodinger = new Person(mVerse);
```

The DTFObject base constructor takes 1 object; the multiverse it belongs in. It's best to just pipe that out through the subclass constructor for the subclass.

Now that we have that, let's evaluate his timeline. To do this, we need two things. First, we need a universe to access his timeline from. Since there's only one, we will just use that. Next, we need to acces Schrodinger's Continuity from that universe. The continuity object represents the timeline for a specific object, in a specific universe, and serves as our main access point to the timeline. Continuity has a read-only indexer where we can access the states on the timeline, and some methods that can help us play with it.

```
    var schrodingerBaseContinuity = mVerse.BaseUniverse.GetContinuity(schrodinger);
    var schrodingerStateAtDay1100 = schrodingerBaseContinuity[1100];
```

So now this is the part that's weird and wonderful. Schrodinger currently exists in a *SuperPosition.* Whenever you create an object, it's timeline is allocated along all the universes, and it's initial state on the timeline is... *all of them, all the time.* At every point on the timeline, Schrodinger is simultaneously preexisting, being born, alive, dying, and deceased, all at the same time. This is what we mean by superposition.

To find out how many states the position encodes, we can check the Uncertainty property of the position.

```
    var uncertainty = schrodingerStateAtDay1100.Uncertainty; // uncertainty = 4
```

Uncertainty is the amount of states encoded in the position minus 1. Therefore, when a position only encodes 1 state at a time, the uncertainty is 0. The uncertainty value we retrieved is 4, because he is in 5 states at once.

The process of reducing uncertainty is constraining, and we do that using the Constrain() method of the Continuity object.

```
    schrodingerBaseContinuity.Constrain(1100, Person.Birth, out _);
```

The constrain method takes 3 arguments. The date at which to constrain, the position to constrain the state to, and an output variable that we don't need to use quite yet. Now that we constrained the state there, let's re-retrieve the position there.

```
    schrodingerStateAtDay1100 = schrodingerBaseContinuity[1100];
    uncertainty = schrodingerStateAtDay1100.Uncertainty;            // uncertainty = 0
    var isBirth = schrodingerStateAtDay1100.Equals(Person.Birth);   // isBirth = true
```

Now that we constrained the position there, all the other states around that point on the timeline have also been constrained to make that make sense. Since we know he was born here, we also know that from the beginning of time to the day 1100, Schrodinger didn't exist yet, and 60 years and 1 day from now, he will die.

```
    schrodingerStateAtDay1099 = schrodingerBaseContinuity[1099]; //PreExistence
    schrodingerStateAtDay23001 = schrodingerBaseContinuity[23001]; //Death
```

Now, let's do something interesting. Using the constrain method, we can also constrain to any position that is transitionable from the position that came before it, whether or not the state is in the set of eigenstates at that date. If such a constraint is executed, *nothing will actually be changed on the timeline,* but instead, a Diff object will be assigned to the output variable.

A Diff object encodes the change that was attempted, and if you'd like, can be used to construct a universe where it did happen. It works like this. Let's say I decided instead that Schrodinger was born 100 days earlier:

```
    schrodingerBaseContinuity.Constrain(1000, Person.Birth, out outDiff); //Nothing actually changes here
    var schrodingerBornEarlierUniverse = new Universe(outDiff);
    var schrodingerBornEarlierContinuity = schrodingerBornEarlierUniverse.GetContinuity(schrodinger);
    
    
    var schrodingerStateAtDay1000 = schrodingerBaseContinuity[1100];                   // PreExistence
    var schrodingerBornEarlierStateAtDay1000 = schrodingerBornEarlierContinuity[1100]; // Birth
```

Even though both continuities access the same date, the states are different because they come from separate parallel universes.

Finally, one of the most important methods of the Continuity class is Select(). Select basically just selects a state at random from the states available at that time to collapse to. However, what makes this important is that the decision is seeded *only by the object reference and the time it's selecting, but not the universe*. This guarentees that an object that exists in two parallel universes will still select the same state if and only if that state has not been directly blocked by the constraint that separated the universe to begin with. For example.

```
    var bob = new Person(mVerse); //Bob is just a rando, and has nothing to do with our boy Schrodinger
    var bobBaseContinuity = mVerse.BaseUniverse.GetContinuity(bob);
    var bobParallelContinuity = schrodingerBornEarlierUniverse.GetContinuity(bob);
    
    var bobBaseState = bobBaseContinuity.Select(1100);
    var bobParallelState = bobParallelContinuity.Select(1100);
    
    var statesEqual = bobBaseState.Equals(bobParallelState); //True
```

The states are equal, despite coming from separate parallel universes, because Bob's state has nothing to do with how early Schrodinger was born. For this reason, Select() should be the main method for reducing uncertainty in the timeline.

So the question is, what if you do want objects states to be affected by one another? That's where our third and final attribute comes in.



## Lateral and Parent Objects
This would be pretty boring if objects states couldn't depend on another. people have family, friends, and enemies that could have it out for them. they live in a country, on a continent, on a planet, in a solar system, in a galaxy. All of those things must preempt their existence.

In the framework, this is represented using **lateral objects**. In the same way that applying constraints to the timeline constrains the neighboring states the come before or after the state on that timeline, lateral objects constrain other objects when constraints are applied to the timeline. Let's try an example.

Say we want another person, let's call her Stacy, to have a mom. Well here's a very unsurprising fact about the relationship between their timelines; _when Stacey was born, Stacey's mom must have been alive_. Obvious thing is obvious, but how would we implement this? You're going to need to do three things with that class we made earlier

```
        private static const MOTHER_KEY = "mother";

        [LateralConstraint(MOTHER_KEY, typeof(Person), (int) State.Pre, (int) State.Birth, (int) State.Life)]
        [Position(1, (int) State.Pre, (int) State.Birth)]
        public static readonly Position PreExistent = Position.Alloc<Person>((int) State.Pre);
        
        [LateralConstraint(MOTHER_KEY, typeof(Person), (int) State.Life)]
        [Position(1, (int) State.Life)]
        public static readonly Position Birth =       Position.Alloc<Person>((int) State.Birth);
        
        [LateralConstraint(MOTHER_KEY, typeof(Person), (int) State.Life, (int) State.Death, (int) State.Deceased)]
        [Position(21900, (int) State.Death)]
        public static readonly Position Life =        Position.Alloc<Person>((int) State.Life);
        
        [LateralConstraint(MOTHER_KEY, typeof(Person), (int) State.Deceased)]
        [Position(1, (int) State.Deceased)]
        public static readonly Position Death =       Position.Alloc<Person>((int) State.Death);
        
        [LateralConstraint(MOTHER_KEY, typeof(Person), (int) State.Deceased)]
        [Position(1, (int) State.Deceased)]
        public static readonly Position Deceased =    Position.Alloc<Person>((int) State.Deceased);

        public Person(Person mother, Multiverse owner) : base(owner){
            AddLateralObject(MOTHER_KEY, mother);
        }
        
        public Person(Multiverse owner) : base(owner){}
        
        public enum State{
            Pre,
            Birth,
            Life,
            Death,
            Deceased
        }
```

1. You're going to need to decide on a string key that identifies what object we're referring to.
2. For each Position made earlier, you need to add a Lateral Constraint attribute. This attribute takes 3 arguments: the string key, a Type object representing the type of the lateral object, and a list of states that are permissible for that object to have when this object is constrained to the position the attribute applies to.
3. You need to add the actual object using the Protected base class method AddLateralObject(). This method takes 2 arguments: the same key we used for the constraint attributes to identify the signature, and the object itself. This can be done using a method, or just do it the constructor.

Now we just create the people

```
        var staceysMom = new Person(mVerse);
        var stacey = new Person(staceysMom, mVerse);
```

Obviously, since we're doing this with the same type of object, Person, we have to have 2 constructors to avoid the bootstrap problem. One to create Stacey, and one to create Stacey's mom. It's important to know that while you only need to create this relationship 1-way, internally this works both ways by inverting the set relation. For example:

```
        var staceyContinuity = mVerse.BaseUniverse.GetContinuity(stacey);
        var staceysMomContinuity = mVerse.BaseUniverse.GetContinuity(staceysMom);

        staceysMomContinuity.Constrain(1000, Person.Alive, out _);
        var staceyAt1000 = staceyContinuity[]; //Here, she could not exist yet, be being born, or alive, but not dead or deceased, because Stacy can't die before her mother does
```

So what about Parent objects? Coming soon.