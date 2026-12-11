---
title: Chess Engine
order: 3
year: 2026
tags: [C++, Algorithms, Minimax]
status: developing
summary: I'm seeking to build a program which evaluates chess positions based on parameters like value, tile control, center control and king exposure
---

## Overview

I'm seeking to build a program which evaluates chess positions based on parameters like value, tile control, center control and king exposure. The idea is to generate a chess board, calculate the options until certain depth (for the moment I can test 3-4) and build a NegaMax(a variation of MiniMax) tree with alpha-beta prunning and a very basic improvement of eficiency which is to apply the filter to some positions in order to decide the order of exploration instead of doing a regular DFS.

## Motivation

I would like to achieve two things. First of all, I like playing chess, and I like the idea of dedicating a project to it, specially one that involves creating a tool which plays better than me. In addition, I would like to start a series of projects related with the concept of analizing "positions" and deciding which are the better options and specially breaking up which features make that option the best one or the least-bad one.

## Architecture

First of all I will need a chess board with working pieces and all the chess mechanics such as checkmate, stalemate, check, castling, en-passant and movements and captures of pieces.

After that, I can start with the evaluation. As of this early-thinking stage, I'm thinking of creating a MiniMax tree with alpha-beta prunning and improving the decision of which child to expand by means of evaluating childs positions. The criteria(at the moment) for the evaluation will be value, tile control, center control and king exposure. 

## Results

For the moment I have implemented the chess board, the negamax algorithm and a basic material-driven evaluation function. I have played a few games myself against this early version of the algorithm with depth 3 and 4. With depth 3 the delay is minimal and it cannot be perceived, and it has a performance better than what I expected where it drew the first game and lost the second one but with a respectable game. With depth 4 the delay is perceivable, with a duration of more or less 3-7s, and with a more solid game strategy where the evaluation score was more alike to the chess.com one.

## Challenges & lessons
In the basic material-driven evaluation, it had some flaws like developing the knight to the sides of the board, make a lot of queen moves and in slow positions it simply wasted moves due to the lack of material win within its depth. I will improve this strategy in the following versions.s

Another dificulty/challenge was that it did a lot of draws by 3-fold repetition. This should be resolved in the 1.1 version

