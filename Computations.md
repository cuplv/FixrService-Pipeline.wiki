The Computation Steps are how you manipulate data from store to store. They can be found in the computations subsection of BigGlue.

## Mapper
When ran by the platform, a mapper takes in an input from the list of inputs, and computes a list of outputs from that input, comparable to the map function in Scala. When specifying a Mapper, you will need to specify the operation that the mapper will do, e.g.
```
case class AddOne(I[Int], I[Int])(input => List(I(input.a+1)))
```
would be a mapper that adds one to each of its inputs, so if you put `List(I(1), I(2), I(3))` into the Mapper, you would get back `List(I(2), I(3), I(4))`.

When building a pipe with a map, you write `input :--Mapper--> output`.

## Reducer
A Reducer is specified as 
```
class Reducer[Input <: Identifiable[Input], Output <: Identifiable[Output]]( groupBy: Input => Identity[Output], fold: Input => Output => Output, zero: Output )
```
When ran by the platform, a reducer folds a list into different structures specified by `groupBy`. The `fold` takes the input value and the partially folded output value and creates another output value. The zero value is the value to begin folding in on. It's comparable to the fold functions in Scala. 

When building a pipe with a reducer, you write `input :-+Reducer+-> output`.

## Pairwise Composers
When run by a platform, a pairwise composer takes two lists of inputs and combines then in a way to get one list of outputs. Pairwise composers are specified as 
```
class PairwiseComposer[InputL <: Identifiable[InputL], InputR <: Identifiable[InputR], Output <: Identifiable[Output]]
   (filter: InputL => InputR => Boolean, compose: InputL => InputR => Output)
```
where filter shows which of the pairs will be accepted to be composed into an output. The compose step actually composes the two inputs into the output.

To run a Pairwise Composer, you would call 
```
(input1 || input2) :-*PairwiseComposer*-> output
```

### Subsets of Pairwise Composers

The only built in subset of a Pairwise Composer currently is the Cartesian product. It's filter is always true, and it combines the two lists into one list of pairs. E.g., if I had a `List(I(1), I(2))` and a `List(I(3), I(4))`, the output of the Pairwise Composer would be `List(Pair(I(1), I(3)), Pair(I(2), I(3)), Pair(I(1), I(4)), Pair(I(2), I(4)))`.

To run the Cartesian Product, you would call: 
```
(input1 || input2) :-*Compute.CartesianProduct[Input1, Input2]*-> output
```

