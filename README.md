# digital-clock-using-registers-and-seven-segment-digital-tubes
Using registers and seven segment digital tubes, implement an electronic clock using Logisim
### 电子时钟
利用寄存器和七段数码管, 实现一个电子时钟, 具备"分"和"秒"的功能.
本项目在logisim上仿真运行，使用16进制数码显示代替七段数码管，本质是一样的，这样可以减少连线，减少译码器的使用

| **Clock (时钟)**     | 产生 1Hz 的脉冲信号 |
| ------------------ | ------------ |
| **Register (寄存器)** | **实现计数器功能**  |
| **16进制数码显示/七位数码管** | **显示数字**     |
| **加法器**            | **实现自动加数**   |
| **比较器**                | **实现进制**         |
#### 步骤 1：制作一个 10 进制计数器（用于秒个位、分个位）
添加电路counter_10，利用寄存器、加法器和比较器连接成为10进制计数器

具体连接如下图所示：
<img width="875" height="780" alt="Pasted image 20260609161603" src="https://github.com/user-attachments/assets/e03808ba-f560-46c3-b09d-99a23a115d4e" />

#### 步骤 2：制作一个 6 进制计数器（用于秒十位、分十位）
添加电路counter_6，利用寄存器、加法器和比较器连接成为10进制计数器

具体连接如下图所示：
<img width="881" height="848" alt="Pasted image 20260609161623" src="https://github.com/user-attachments/assets/6c83bc58-1f92-4f4a-b9a7-f7047b97170f" />


### 步骤 3：级联成“秒”和“分”模块

回到主电路（main）：

1. **秒模块**：放置一个 10进制计数器（个位）和一个 6进制计数器（十位）。
    
    - 把主时钟 `Clock` 接到个位的时钟输入端（`Tick`）。
        
    - 把个位的**进位输出**接到十位的时钟输入端。这样，个位满 10，十位才加 1。
        
2. **分模块**：再放置一个 10进制计数器（分个位）和一个 6进制计数器（分十位）。
    
    - 把秒十位的**进位输出**，接到分个位的时钟输入端。
        
    - 把分个位的**进位输出**，接到分十位的时钟输入端。
    
3. 将分秒的个位十位输出与16进制数码显示连接即可
具体连接如下图所示：
<img width="1659" height="442" alt="Pasted image 20260609161737" src="https://github.com/user-attachments/assets/8b5220db-ada2-4e08-8ab1-e831aa467846" />
