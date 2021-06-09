# Evaluation Metrics

We need our evaluation metrics to evaluate the accuracy of our answers. The accuracy of our answers depend on either:
- The formula being correct (I)
- The formula received been equally valid or a very good approximation to the expect formula when evaluated (II)

## Table of Contents
- [Idea 1](#Idea-1)
- [Idea 2](#Idea-2)
- [Idea 3](#Idea-3)

The following ideas could be used in tandem, as well as individually. The main issue we have to surmount is getting accuracy while also keeping in mind that integral symmetries produce very chaotic maps.

## Idea 1

A k-nearest neighbor classifier based on lexicograph / regex difference to closest neighboring formulas. May not be possible at all, since integration symmetries produce chaotic maps.

## Idea 2

A continous regression \+ classification metric that uses polynomial approximations to evaluate the accuracy. May not be possible at all, since integration symmetries produce chaotic maps.

## Idea 3

Using polynomial winding numbers (based on the theory that they can describe the zeroes of a field, which can unqiuely identify a field up to an ideal's constant term) to describe input and output formulas. May not be possible at all, since integration symmetries produce chaotic maps.
