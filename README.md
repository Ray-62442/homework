# 第二次作业
第1题：PB0双边沿外部中断，ms_tick记时，≥1s进快闪，20ms消抖。TIM2 PSC=71 ARR=999 (1ms)。
第2题：TIM2 PSC=71 ARR=999呼吸灯；TIM3 PSC=71 ARR=19999舵机50Hz。
角度 = (CCR - 1000) / 4000 * 180°
CCR = 1000 + 角度 / 180 * 4000
第3题：PA0=ADC1_IN0，V = code * 3.3 / 4095
