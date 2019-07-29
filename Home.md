# DIH -Digital Information Hiding workstation
A program developed for bachelor thesis researchers.  
The program takes audio .WAV * *(PCM, 16 bit deapth)* * file.  
## Functionality
- Embedding ASCII characters stream into audio signal data in audio file  
- Extracting ASCII characters from selected audio signal  
## Implemented methods
- LSB (Least Significant Bit)
- Parity Coding
- Direct-sequence spread spectrum
- Phase Coding
# Demo
1. Select audio file
![Select audio file case](https://github.com/Ary0n-Z/InformationHiding/blob/master/development/Demo/main.PNG)
2. Select and configure method
![Select and configure method case](https://github.com/Ary0n-Z/InformationHiding/blob/master/development/Demo/method.PNG)
3. Embed message
![Embed message case](https://github.com/Ary0n-Z/InformationHiding/blob/master/development/Demo/Embed.PNG)
# Results
Hidden message in audio signal. For example, spectrogram of signals:  
* Cover (original) signal:  
![Spectrogram of original signal](https://github.com/Ary0n-Z/InformationHiding/blob/master/development/Demo/Spectrograme-Phase_1.PNG)
* Signal with embedded message using phase coding method with small FFT(Fast Fourier transform) window size (some noises exists):  
![Spectrogram of signal with embedded message](https://github.com/Ary0n-Z/InformationHiding/blob/master/development/Demo/Spectrograme-Phase_2.PNG)
