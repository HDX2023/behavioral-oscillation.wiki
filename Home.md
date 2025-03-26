Welcome to the behavioral-oscillation wiki!

## No Detrending
**Number of subjects**: 31  
**Number of time points**: 21  
**Significant frequency**: **7 Hz**

### Raw Data
![Raw Data](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/no%20detrend/raw%20data.png)

### FFT P-value
![FFT P-value](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/no%20detrend/p_value.png)

### FFT Corrected
![FFT Corrected](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/no%20detrend/fft.png)
---

## U-shape Detrending
```matlab
p = polyfit(x, y, 2);  
trend(i, :) = polyval(p, x);  
detrended_data(i, :) = y - trend(i, :);
```
**Significant frequency**: **9 Hz**

### Raw Data
![Raw Data](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/no%20detrend/raw%20data.png)

### Trend
![Trend](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20ushape/trend%20data%20ushape.png)

### Detrended Data
![Detrended Data](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20ushape/detrended%20data%20ushape.png)

### FFT P-value
![FFT P-value](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20ushape/p_value%20ushape.png)

### FFT Corrected
![FFT Corrected](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20ushape/fft(0.2047%20%2B0.002).png)

---

### trend data for each subs
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20ushape/data_trend(p1).png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20ushape/data_trend(p2).png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20ushape/data_trend(p3).png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20ushape/data_trend(p4).png)

---

## Movmean Detrending (Song et al. 2014)
```matlab
% 滑动窗口大小 90 ms
window_size = 9;  
% 计算趋势信号
trend = movmean(data, window_size, 2, 'Endpoints', 'shrink'); % step = 10 ms
% 去趋势
detrended_data = data - trend;
```

**Significant frequency**: **[14 21] Hz**

### Raw Data
![Raw Data](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/no%20detrend/raw%20data.png)

### Trend
![Trend](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20movmean/trend_movmean.png)

### Detrended Data
![Detrended Data](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20movmean/detrended_data_movmean.png)

### FFT P-value
![FFT P-value](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20movmean/pvalue_movmean.png)

### FFT Corrected
![FFT Corrected](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20movmean/fft_ws_90.png)

---

### trend data for each subs
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20movmean/data_trend_p1_movmean.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20movmean/data_trend_p2_movmean.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20movmean/data_trend_p3_movmean.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20movmean/trend_data_movmean_p4.png)

---

## Two-Phase Linear Detrending ([-100,0] & [10,100])
```matlab
% 1. 对 [-100,0] 进行线性拟合
idx1 = t <= 0;  
p1 = polyfit(t(idx1), y(idx1), 1);  
trend1 = polyval(p1, t(idx1));

% 2. 对 [10,100] 进行线性拟合
idx2 = t > 0;  
p2 = polyfit(t(idx2), y(idx2), 1);  
trend2 = polyval(p2, t(idx2));

% 3. 组合趋势
trend(sub, :) = [trend1 trend2];

% 4. 计算去趋势数据
detrended_data(sub, :) = y - trend(sub, :);
```

### Raw Data
![Raw Data](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/no%20detrend/raw%20data.png)

### Trend
![Trend](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20saparately/trend_separte.png)

### Detrended Data
![Detrended Data](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20saparately/detrend_seperate.png)

### FFT P-value
![FFT P-value](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20saparately/p_value_separate.png)

### FFT Corrected
![FFT Corrected](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20saparately/fft_seperate.png)

---

### trend for each subs
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20saparately/data_trend_separate_p1.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20saparately/data_trend_separate_p2.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20saparately/data_trend_separate_p3.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20saparately/data_trend_separate_p4.png)

---

### exclude subs
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/delete%20data/sub%206.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/delete%20data/sub%2010.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/delete%20data/sub%2012.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/delete%20data/sub%2033.png)