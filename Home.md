Welcome to the behavioral-oscillation wiki!

## No Detrending
num_subjects = 31; num_timepoints = 21; significant_freq = 7 Hz

raw data
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/no%20detrend/raw%20data.png)
fft_pvalue
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/no%20detrend/p_value.png)
fft_corrected
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/no%20detrend/fft.png)

## U-shape Detrending

p = polyfit(x, y, 2);  trend(i,:) = polyval(p, x); detrended_data(i, :) = y - trend(i,:);
significant_freq = 9 Hz

raw data
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/no%20detrend/raw%20data.png)
trend
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20ushape/trend%20data%20ushape.png)
detrend data
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20ushape/detrended%20data%20ushape.png)
fft_pvalue
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20ushape/p_value%20ushape.png)
fft_corrected
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20ushape/fft(0.2047%20%2B0.002).png)
detrend data for each subs
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20ushape/data_trend(p1).png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20ushape/data_trend(p2).png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20ushape/data_trend(p3).png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20ushape/data_trend(p4).png)

## Movmean Detrending
(Song et al. 2014)
% 滑动窗口大小 90 ms
window_size = 9; 
% 计算趋势信号
trend = movmean(data, window_size, 2, 'Endpoints', 'shrink'); % step = 10 ms
% 去趋势
detrended_data = data - trend;

raw data
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/no%20detrend/raw%20data.png)
trend 
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20movmean/trend_movmean.png)
detrend data
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20movmean/detrended_data_movmean.png)
fft_pvalue
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20movmean/pvalue_movmean.png)
fft_corrected
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20movmean/fft_ws_90.png)
trend data for each subs
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20movmean/data_trend_p1_movmean.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20movmean/data_trend_p2_movmean.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20movmean/data_trend_p3_movmean.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20movmean/trend_data_movmean_p4.png)

## [-100,0] [10,100] 分两段线性Detrending

% 1. 对 [-100,0] 进行线性拟合
idx1 = t <= 0; p1 = polyfit(t(idx1), y(idx1), 1); trend1 = polyval(p1, t(idx1));
% 2. 对 [10,100] 进行线性拟合
idx2 = t > 0; p2 = polyfit(t(idx2), y(idx2), 1); trend2 = polyval(p2, t(idx2));
% 3. 组合趋势
trend(sub,:) = [trend1 trend2];
% 4. 计算去趋势数据
detrended_data(sub, :) = y - trend(sub,:);

raw data
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/no%20detrend/raw%20data.png)
trend
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20saparately/trend_separte.png)
detrend data
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20saparately/detrend_seperate.png)
fft_pvalue
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20saparately/p_value_separate.png)
fft_corrected
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20saparately/fft_seperate.png)
trend for each subs
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20saparately/data_trend_separate_p1.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20saparately/data_trend_separate_p2.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20saparately/data_trend_separate_p3.png)
![](https://github.com/HDX2023/behavioral-oscillation/blob/main/selected%20data%20ana/detrend%20saparately/data_trend_separate_p4.png)