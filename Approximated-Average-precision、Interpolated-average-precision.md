![pr](https://github.com/fountainhead-gq/MachineLearning/blob/master/images/cutoff-pr.png)

![pre_recall](https://github.com/fountainhead-gq/MachineLearning/blob/master/images/precision-recall.png)

## Approximated Average precision

![](https://github.com/fountainhead-gq/MachineLearning/blob/master/images/average%20precision.png)

Approximated Average Precision的值    
=(1 * （0.2-0）) + (1 * (0.4-0.2)) + (0.66 * (0.4-0.4)) + (0.75 * (0.6-0.4)) + (0.6 * (0.6-0.6)) + (0.66 * (0.8-0.6)) + (0.57 * (0.8-0.8)) + (0.5 * (0.8-0.8)) + (0.44 * (0.8-0.8)) + (0.5 * (1-0.8)) = 0.782.

=(1 * 0.2) + (1 * 0.2) + (0.66 * 0) + (0.75 * 0.2) + (0.6 * 0) + (0.66 * 0.2) + (0.57 * 0) + (0.5 * 0) + (0.44 * 0) + (0.5 * 0.2) = 0.782.

通过计算可以看到，那些Recall值没有变化的地方（数值为0），对增加Average Precision值没有贡献。

## Interpolated Average Precision
![](https://github.com/fountainhead-gq/MachineLearning/blob/master/images/inter-average-precision.png)

![](https://github.com/fountainhead-gq/MachineLearning/blob/master/images/precision-recall1.png)
![](https://github.com/fountainhead-gq/MachineLearning/blob/master/images/precision-recall2.png)

很明显 Approximated Average Precision与精度曲线挨的很近，而使用Interpolated Average Precision算出的Average Precision值明显要比Approximated Average Precision的方法算出的要高。