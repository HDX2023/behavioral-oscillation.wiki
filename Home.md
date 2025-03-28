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

## S-G Detrending_5
```matlab
w = 5; % 窗口大小
polyOrder = 2; % 多项式阶数
trend = sgolayfilt(permute_data, polyOrder, w, [], 2); % 按时间维度进行滤波
detrend_data = data - trend;
```
**Significant frequency**: **5-8 Hz、11-12 Hz**

### Raw Data
![Raw Data](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/no%20detrend/raw%20data.png)

### Trend
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20sg/w_5/trend%20all.png)
### Detrend all
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20sg/w_5/detrend%20all.png)

### Detrend data for each subs
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20sg/w_5/detrend%20P1.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20sg/w_5/detrend%20P2.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20sg/w_5/detrend%20P3.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20sg/w_5/detrend%20P4.png)

### P_value
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20sg/w_5/p_value.png)

### fft_corrected
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20sg/w_5/fft.png)

---

## S-G Detrending_7
```matlab
w = 7; % 窗口大小
polyOrder = 2; % 多项式阶数
trend = sgolayfilt(permute_data, polyOrder, w, [], 2); % 按时间维度进行滤波
detrend_data = data - trend;
```
**Significant frequency**: **7 Hz**

### Trend
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20sg/w_7/trend%20all.png)

### Detrend all
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20sg/w_7/detrend%20all.png)

### Detrend data for each subs
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20sg/w_7/detrend%20p1.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20sg/w_7/detrend%20p2.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20sg/w_7/detrend%20p3.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20sg/w_7/detrend%20p4.png)

### P_value
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20sg/w_7/p_value.png)

### fft_corrected
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20sg/w_7/fft_w7.png)

## S-G Detrending_9
```matlab
w = 9; % 窗口大小
polyOrder = 2; % 多项式阶数
trend = sgolayfilt(permute_data, polyOrder, w, [], 2); % 按时间维度进行滤波
detrend_data = data - trend;
```
### Trend
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20sg/w_9/trend%20all.png)

### Detrend all
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20sg/w_9/detrend%20all.png)

### Detrend data for each subs
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20sg/w_9/detrend%20p1.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20sg/w_9/detrend%20p2.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20sg/w_9/detrend%20p3.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20sg/w_9/detrend%20p4.png)

### P_value
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20sg/w_9/p_value.png)

### fft_corrected
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20sg/w_9/fft.png)

## U-shape Detrending
```matlab
p = polyfit(x, y, 2);  
trend(i, :) = polyval(p, x);  
detrended_data(i, :) = y - trend(i, :);
```

### Raw Data
![Raw Data](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/no%20detrend/raw%20data.png)

### Trend
![Trend](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20ushape/trend%20data%20ushape.png)

### Detrended Data
![Detrended Data](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20ushape/detrended%20data%20ushape.png)

### Detrended Data for each subs
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20ushape/detrend%20p1.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20ushape/detrend%20p2.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20ushape/detrend%20p3.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20ushape/detrend%20p4.png)

### permute raw_data P-value
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20ushape/permutecorr_pvalue.png)

### FFT Corrected
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20ushape/permutecorr_fft.png)
---

### exclude subs
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/delete%20data/sub%206.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/delete%20data/sub%2010.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/delete%20data/sub%2012.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/delete%20data/sub%2033.png)