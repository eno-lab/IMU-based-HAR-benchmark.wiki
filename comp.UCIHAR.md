# Update: 2023_11_02
- confirmed: source code or trained model is available.

| confirmed | study | year | note | acc | mf1 | wf1 | note|
| ----: | :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| x | [Y. Enokibori](https://github.com/eno-lab/rTsfNet) | 2023 | rTsfNet | 97.76 | 0.9779 | 0.9776 | -|
|  | A. Ignatov [11] | 2018 | CNN + stat. f. + data-centering | 97.63 | - | - | use test set info.|
|  | W. Jiang et al. [12] | 2015 | 2D FFT + CNN + SVM | 97.59 | - | - | ensemble|
| x | S. Ek et al. [37] | 2023 | Transformer based | - | 0.9720? | 0.9720? | no detailed definition of F-Score 97.20. Is it meaning 0.9720 on wf1 or mf1? |
| x | [Y. Enokibori](https://github.com/eno-lab/rTsfNet) | 2023 | rTsfNet, no mh-3D-rotation | 96.71 | 0.9675 | 0.9670 | -|
|  | L. Lu et al. [18] | 2022 | CNN + GRU | 96.67 | - | - | -|
|  | D. Anguita et al.[2] | 2013 | SVM + 561 hc. features | 96.37 | 0.9638 | 0.9636 | reference|
|  | A. Ignatov [11] | 2018 | CNN + stat. feature | 96.06 | - | - | -|
|  | C.A. Ronao et al.[25] | 2016 | FFT + CNN | 95.75 | - | - | -|
|  | Z.N. Khan et al.[13] | 2021 | Attention + CNN | 95.40 | - | - | -|
|  | A. Dahou et al.[6] | 2022 | DNN + BAOA + SVM | 95.33 | 0.9533 | - | ensemble|
|  | Y. Dong et al.[8] | 2020 | DSMT | 95.31 | 0.9467 | - | -|
|  | W. Jiang et al.[12] | 2015 | 2D FFT + CNN | 95.18 | - | - | -|
|  | K. Xia et al.[34] | 2020 | LSTM-CNN | 95.14 | 0.9525 | - | -|
|  | J. He et al.[9] | 2019 | SVL + RNN + Attention | 94.80 | - | - | -|
|  | C.A. Ronao et al.[25] | 2016 | CNN | 94.79 | - | - | -|
|  | C. Xu et al.[35] | 2019 | CNN + LSTM | 94.60 | - | - | -|
|  | N. Tufre et al.[31] | 2020 | LSTM | 93.70 | 0.8260 | - | -|
|  | Y. Zhao et al.[36] | 2018 | Bi-LSTM | 93.60 | - | - | -|
|  | K. Wang et al.[33] | 2019 | Attention + CNN | 93.41 | - | - | -|
|  | C.A Ronao[26] | 2017 | Hierarchical Continuous HMM | 93.18 | - | - | -|
|  | V. Bianchi et al.[5] | 2019 | CNN | 92.50 | 0.9210 | -|
|  | Y. Li et al.[17] | 2014 | Stacked Auto Encoders + SVM | 92.16 | - | - | -|
|  | Y. Li et al.[17] | 2014 | PCA + SVM | 91.82 | - | - | -|
|  | C.A. Ronao et al.[23] | 2014 | HMM | 91.76 | - | - | -|
|  | H. Li et al.[16] | 2020 | Bi-LSTM | 91.21 | 0.9001 | - | -|
|  | C.A. Ronao et al.[24] | 2015 | CNN | 90.89 | - | - | -|
|  | S. Seto et al.[27] | 2015 | DTW | 89.00 | - | - | -|
|  | D. Anguita et al.[1] | 2012 | Handcrafted features + SVM | 89.00 | - | - | -|
|  | Y.J. KIM et al.[14] | 2015 | HMM | 83.51 | - | - | -|

# REFERENCES
- [1] Davide Anguita, Alessandro Ghio, Luca Oneto, Xavier Parra, and Jorge L. Reyes-Ortiz. 2012. Human Activity Recognition on Smartphones Using a Multiclass Hardware-Friendly Support Vector Machine. In Ambient Assisted Living and Home Care, José Bravo, Ramón Hervás, and Marcela Rodríguez (Eds.). Springer Berlin Heidelberg, Berlin, Heidelberg, 216–223.
- [2] Davide Anguita, Alessandro Ghio, Luca Oneto, Xavier Parra, Jorge Luis Reyes-Ortiz, et al. 2013. A public domain dataset for human activity recognition using smartphones.. In Esann, Vol. 3. 3.
- [5] Valentina Bianchi, Marco Bassoli, Gianfranco Lombardo, Paolo Fornacciari, Monica Mordonini, and Ilaria De Munari. 2019. IoT Wearable Sensor and Deep Learning: An Integrated Approach for Personalized Human Activity Recognition in a Smart Home Environment. IEEE Internet of Things Journal 6, 5 (2019), 8553–8562. https://doi.org/10.1109/JIOT.2019.2920283
- [8] Yilin Dong, Xinde Li, Jean Dezert, Mohammad Omar Khyam, Md Noor-A-Rahim, and Shuzhi Sam Ge. 2020. DSmT-Based Fusion Strategy for Human Activity Recognition in Body Sensor Networks. IEEE Transactions on Industrial Informatics (Feb. 2020). https://doi.org/10.1109/TII.2020.2976812
- [9] Jun He, Qian Zhang, Liqun Wang, and Ling Pei. 2019. Weakly Supervised Human Activity Recognition From Wearable Sensors by Recurrent Attention Learning. IEEE Sensors Journal 19, 6 (2019), 2287–2297. https://doi.org/10.1109/JSEN.2018.2885796
- [11] Andrey Ignatov. 2018. Real-time human activity recognition from accelerometer data using Convolutional Neural Networks. Applied Soft Computing 62 (2018), 915–922. https://doi.org/10.1016/j.asoc.2017.09.027
- [12] Wenchao Jiang and Zhaozheng Yin. 2015. Human Activity Recognition Using Wearable Sensors by Deep Convolutional Neural Networks. In Proceedings of the 23rd ACM International Conference on Multimedia (Brisbane, Australia) (MM ’15). Association for Computing Machinery, New York, NY, USA, 1307–1310. https://doi.org/10.1145/2733373.2806333
- [13] Zanobya N. Khan and Jamil Ahmad. 2021. Attention induced multi-head convolutional neural network for human activity recognition. Applied Soft Computing 110 (2021), 107671. https://doi.org/10.1016/j.asoc.2021.107671
- [14] Yong-Joong Kim, Bong-Nam Kang, and Daijin Kim. 2015. Hidden Markov Model Ensemble for Activity Recognition Using Tri-Axis Accelerometer.  In 2015 IEEE International Conference on Systems, Man, and Cybernetics. 3036–3041. https://doi.org/10.1109/SMC.2015.528
- [16] Haobo Li, Aman Shrestha, Hadi Heidari, Julien Le Kernec, and Francesco Fioranelli. 2020. Bi-LSTM Network for Multimodal Continuous Human Activity Recognition and Fall Detection. IEEE Sensors Journal 20, 3 (2020), 1191–1201. https://doi.org/10.1109/JSEN.2019.2946095
- [17] Yongmou Li, Dianxi Shi, Bo Ding, and Dongbo Liu. 2014. Unsupervised Feature Learning for Human Activity Recognition Using Smartphone Sensors. In Mining Intelligence and Knowledge Exploration, Rajendra Prasath, Philip O’Reilly, and T. Kathirvalavakumar (Eds.). Springer International Publishing, Cham, 99–107.
- [18] Limeng Lu, Chuanlin Zhang, Kai Cao, Tao Deng, and Qianqian Yang. 2022. A Multichannel CNN-GRU Model for Human Activity Recognition. IEEE Access 10 (2022), 66797–66810. https://doi.org/10.1109/ACCESS.2022.3185112
- [21] Daniel Roggen, Alberto Calatroni, Mirco Rossi, Thomas Holleczek, Kilian Förster, Gerhard Tröster, Paul Lukowicz, David Bannach, Gerald Pirkl, Alois Ferscha, Jakob Doppler, Clemens Holzmann, Marc Kurz, Gerald Holl, Ricardo Chavarriaga, Hesam Sagha, Hamidreza Bayati, Marco Creatura, and José del R. Millàn. 2010. Collecting complex activity datasets in highly rich networked sensor environments. In 2010 Seventh International Conference on Networked Sensing Systems (INSS). 233–240. https://doi.org/10.1109/INSS.2010.5573462
- [23] Charissa Ann Ronao and Sung-Bae Cho. 2014. Human activity recognition using smartphone sensors with two-stage continuous hidden Markov models. In 2014 10th International Conference on Natural Computation (ICNC). 681–686. https://doi.org/10.1109/ICNC.2014.6975918
- [24] Charissa Ann Ronao and Sung-Bae Cho. 2015. Deep Convolutional Neural Networks for Human Activity Recognition with Smartphone Sensors. In Neural Information Processing, Sabri Arik, Tingwen Huang, Weng Kin Lai, and Qingshan Liu (Eds.). Springer International Publishing, Cham, 46–53.
- [25] Charissa Ann Ronao and Sung-Bae Cho. 2016. Human activity recognition with smartphone sensors using deep learning neural networks. Expert Systems with Applications 59 (2016), 235–244. https://doi.org/10.1016/j.eswa.2016.04.032
- [26] Charissa Ann Ronao and Sung-Bae Cho. 2017. Recognizing human activities from smartphone sensors using hierarchical continuous hidden Markov models. International Journal of Distributed Sensor Networks 13, 1 (2017), 1550147716683687. https://doi.org/10.1177/1550147716683687
- [27] Skyler Seto, Wenyu Zhang, and Yichen Zhou. 2015. Multivariate Time Series Classification Using Dynamic Time Warping Template Selection for Human Activity Recognition. In 2015 IEEE Symposium Series on Computational Intelligence. 1399–1406. https://doi.org/10.1109/SSCI.2015.199
- [31] Nilay Tufek, Murat Yalcin, Mucahit Altintas, Fatma Kalaoglu, Yi Li, and Senem Kursun Bahadir. 2020. Human Action Recognition Using Deep Learning Methods on Limited Sensory Data. IEEE Sensors Journal 20, 6 (2020), 3101–3112. https://doi.org/10.1109/JSEN.2019.2956901
- [33] Kun Wang, Jun He, and Lei Zhang. 2019. Attention-Based Convolutional Neural Network for Weakly Labeled Human Activities’ Recognition With Wearable Sensors. IEEE Sensors Journal 19, 17 (2019), 7598–7604. https://doi.org/10.1109/JSEN.2019.2917225
- [34] Kun Xia, Jianguang Huang, and Hanyu Wang. 2020. LSTM-CNN Architecture for Human Activity Recognition. IEEE Access 8 (2020), 56855–56866.  https://doi.org/10.1109/ACCESS.2020.2982225
- [35] Cheng Xu, Duo Chai, Jie He, Xiaotong Zhang, and Shihong Duan. 2019. InnoHAR: A Deep Neural Network for Complex Human Activity Recognition.  IEEE Access 7 (2019), 9893–9902. https://doi.org/10.1109/ACCESS.2018.2890675
- [36] Yu Zhao, Rennong Yang, Guillaume Chevalier, Ximeng Xu, and Zhenxing Zhang. 2018. Deep residual bidir-LSTM for human activity recognition using wearable sensors. Mathematical Problems in Engineering 2018 (2018), 1–13.
- [37] Ek, S., Portet, F. & Lalanda, P. Transformer-based models to deal with heterogeneous environments in Human Activity Recognition. Pers Ubiquit Comput 27, 2267–2280 (2023). https://doi.org/10.1007/s00779-023-01776-3.
