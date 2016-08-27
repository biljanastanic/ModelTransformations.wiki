_NOTE: The project is a result of group work_

#Introduction

This project was about designing a modeling language for simplified object-oriented target platforms. The language should exploit separations of concerns by means of two different metamodels - one for the structure of the program and one for the behavior of the program. The structure should include classes, attributes and methods. The behavior should include assignments, a conditional expression and an iteration construct.

The goal of this project was to create two metamodels - one for the structure and one for the behavior. We had an option to create a model-to-model transformation in QVTo that creates an intermediate model with the help of the metamodels. Finally, there should be defined a model-to-text transformation using Xpand that generates code in the selected target programming language derived from the previous mentioned models.


#Metamodels
##Behaviour
This metamodel represents the behavior of our language. The behavior model has seven classes:

**Condition:**
Condition contains an expression in the form of a String.

**Body:**
This represents the actual body where the operations go.

**If:**
The If class represents a _if_ clause, it can have one or two Body(s) - one for the _if_ and one for the _else_. It also contains a "Condition".

**While:**
This class represents the while loop. It has one Body and one Condition.

**MethodFather:**
This is the container for the method. It has three attributes: _MethodVisibility_, _returnType_ and _methodName_. These attributes are explained in the structure section. The class contains zero or more Operations.

**Operation:**
The Operation class represents the different operations -  it can be: if clauses, while loops and assignments.

**Assignment:**
This class represents an assignment in our language. It has two _attributes_, _variableName_ and _variableValue_.

##Structure:
This metamodel represents the structure of our language. The structure metamodel has four classes:

**Package:**
The Package is composed by zero or more classes. This can be seen as a container similar to the package folder in Eclipse.

**Class:**
This represents a class in our language. The Class have one attribute _Name_ which corresponds to the name of the class. The class can have zero or more abstract methods. The class can also have zero or more Attribute(s).

**Attribute:**
This represents an attribute in our structure. All Attributes have a name, a type and a value.

**AbstractMethod:**
This represents an abstract method. The abstract method needs to have a method name, a return type like (int or String) and a method visibility (Public, Private etc..). The abstract method can have zero or more Attribute(s).

#Transformations

##M2M
The model-to-model transformation takes one structure metamodel and one behavior metamodel. The models are then merged and an intermediate model is created. This model can then be used for creating everything that is necessary to be able to run the model-to-text transformation and get the executable code.

First, the user should create behavior and structure models and create objects. Afterwards, the user should run the transformation. The user should not forget to define behavior and structure models as input and let the output be default. Once the transformation is done, the user should take the generated “SBTransformer.StructuralBehavior” model and put it in the model package of our M2T transformation ( mdh411.m2t.generator.project/src/model/... )
_NOTE: It is also necessary to change the path of the workflow.properties file to the new created model! Otherwise the default one will be used!_


##M2T
Our model-to-text-transformation takes the “StructuralBehavior” model that was generated in the previous transformation. The output is executable Java code.