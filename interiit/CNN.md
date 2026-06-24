
![[Pasted image 20251112142233.png]]
model with depthwise seperable convolution layers lr 1^-3, 20 epochs


![[Pasted image 20251112143804.png]]
changed fc layer 2 to have 256 iput to 4 classes, 

14 37 = model 2
finetuned model 2 with some more data of interferer
16 04 = model 3 

rn precision is around 92 but recall is bad 

20251112_195908 = model 4
changes were mostly elu instead of relu to get more stability


![[Pasted image 20251112214502.png]]

doubled the dataset and trained again for belo

![[Pasted image 20251112220446.png]]

hard dataset inference below 
![[Pasted image 20251112223744.png]]
![[Pasted image 20251112223817.png]]
![[Pasted image 20251112223928.png]]
![[Pasted image 20251112224055.png]]
![[Pasted image 20251112224559.png]]
![[Pasted image 20251112224608.png]]
grad_cam images showing CNN layers learning/extracting correct features, FC layer is responsible for making the decision for each class CNN layers are similarly activated

occlusion maps on easy dataset shows model has learned correct stuff like see this, like if i remove this part of the image probability instantly drops so model has learnind correctly

![[Pasted image 20251112224739.png]]
 
![[precision_recall_curve.png]]
**main = final precision recall**
![[confusion_BLE.png]]
![[confusion_Microwave.png]]
![[confusion_WiFi.png]]
![[confusion_ZigBee.png]]

```
inference report

Total signals: 500
Total inference time: 0.4197s
Average time per signal: 0.0008s = 8ms per signal

System-wide CPU usage (0.1s avg): 8.6%
CPU time (user+system): 0.0200 s

Signal 1: Inference Time = 0.003813s | CPU Usage = 50.00% 
Signal 2: Inference Time = 0.004970s | CPU Usage = 37.50% 
Signal 3: Inference Time = 0.005357s | CPU Usage = 37.50% 
Signal 4: Inference Time = 0.007146s | CPU Usage = 83.35% 
Signal 5: Inference Time = 0.007462s | CPU Usage = 85.70% 
Signal 6: Inference Time = 0.007847s | CPU Usage = 41.65% 
Signal 7: Inference Time = 0.007908s | CPU Usage = 41.65%
Signal 8: Inference Time = 0.008272s | CPU Usage = 100.00% 
Signal 9: Inference Time = 0.008669s | CPU Usage = 43.75% 
Signal 10: Inference Time = 0.008383s | CPU Usage = 100.00%

Overall multi-label accuracy: 93.50%
WiFi accuracy: 100.00%
ZigBee accuracy: 93.60%
Microwave accuracy: 95.20%
BLE accuracy: 85.20%
Macro Precision: 88.22% | Recall: 91.43% | F1: 89.78%
Micro Precision: 89.69% | Recall: 92.45% | F1: 91.05%


FLOPs: 11,615,744.0, Params: 7,997,524.0
```

| Metric                                    | Description                                                      | Observed Value |
| :---------------------------------------- | :--------------------------------------------------------------- | :------------- |
| **Average inference time per signal**     | Time taken for one forward pass of the model                     | 3.8–8.7 ms     |
| **Per-signal CPU utilization (peak)**     | Instantaneous CPU usage during each inference                    | 37.5–100%      |
| **System-wide CPU usage (0.1 s average)** | Overall CPU usage averaged over 0.1 s intervals during inference | 8.6 %          |
| **Total CPU time (user + system)**        | Total CPU processing time consumed by the model                  | 0.020 s        |
|                                           |                                                                  |                |


| Component                      | Formula / Reasoning                        | Memory (FP32)    | Memory (INT8 Quantized) |
| :----------------------------- | :----------------------------------------- | :--------------- | :---------------------- |
| **Model weights**              | 7.99M × 4 bytes                            | **≈ 32 MB**      | **≈ 8 MB**              |
| **Activations & feature maps** | Typically 3–6× model size during inference | **≈ 100–200 MB** | **≈ 25–50 MB**          |
| **Total Runtime RAM (est.)**   | Sum of above                               | **~200–400 MB**  | **~60–120 MB**          |
so model can be quantised and can be deployed efficiently


how the metrics were calculated : 
```
cpu_percent = psutil.cpu_percent(interval=0.1)
```

```
process = psutil.Process(os.getpid())

dummy_input = torch.randn(1, 1, 64, 64).to(DEVICE)

cpu_start = process.cpu_times()
_ = model(dummy_input)
cpu_end = process.cpu_times()

user_time = cpu_end.user - cpu_start.user
system_time = cpu_end.system - cpu_start.system
print(f"CPU time (user+system): {user_time + system_time:.4f} s")
```

```
N_samples = 10 # number of signals to test
cpu_usages = []
signal_times = []

for i in range(N_samples):
signal = signals_tensor[i:i+1].to(DEVICE) # single signal

cpu_before = psutil.cpu_percent(interval=None)
t0 = time.time()
with torch.no_grad():
logits = model(signal)
probs = torch.sigmoid(logits).cpu().numpy()

t1 = time.time()
cpu_after = psutil.cpu_percent(interval=None)

cpu_signal = (cpu_before + cpu_after) / 2
cpu_usages.append(cpu_signal)
signal_times.append(t1 - t0)

print(f"Signal {i+1}: Inference Time = {t1-t0:.6f}s | CPU Usage = {cpu_signal:.2f}%")
```





![[signal_335.png]]
![[signal_100.png]]
model sometimes confuses wifi or noise  with ble, we can do **temprature scaling** to remove this overconfidence in model


more grad cam images showing model is learning correct features below

![[signal_31_orig.png]]

![[signal_31_cam_class3.png]]
(activation scale is inverted)

![[signal_55_orig.png]]
![[signal_55_cam_class1.png]]
