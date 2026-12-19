---
title: GAMES101课程笔记
published: 2026-08-23
pinned: false
description: 高级物理引擎实战
tags: [学习记录]
category: 基础知识
draft: true
---

# Lagrangian Simulation Approaches
## Mass-spring System
$$
f_{ij}=-k(||x_i-x_j||_2-l_{ij})(\widehat {x_i-x_j}) (Hooke's Law) \\
f_i=\sum_j^{j\neq i}f_{ij} \\
\frac{\partial v_i}{\partial t}=\frac{1}{m_i}f_i (Newton's second law of motion) \\
\frac{\partial x_i}{\partial t}=v_i
$$

## Time integration 
1. Forward Euler(explicit)
$$
v_{t+1}=v_t+\Delta t\frac{f_t}{m} \\
x_{t+1}=x_t+\Delta t v_{t}
$$
2. Semi-implicit Euler(aka. symplectic Euler, explicit)
$$
v_{t+1}=v_t+\Delta t\frac{f_t}{m} \\
x_{t+1}=x_t+\Delta t v_{t+1}
$$
3. Backward Euler(often with Newton's method, implicit)

$$
[\bold I - \beta \Delta t^2 M^{-1}]v_{t+1} = v_t + \Delta t M^{-1}f(x_t)
$$
$\beta = 0 $: forward/semi-implicit Euler(explicit)  
$\beta = \frac{1}{2} $: middle-point(implicit)   
$\beta = 1 $: backward Euler(implicit)  

## Lagrangian fluid simulation: Smoothed particle hydrodynamics