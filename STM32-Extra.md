## We call it multitasking?
*This method requires a "timer interrupt".* 
  
This is another method that allows the code to run without being blocked by delay functions. It works by comparing the current time with the timer to check if it exceeds the specified value. This is useful for tasks that rely on timing but where the code cannot be blocked.  
  
    
```c
uint32_t count;
uint32_t lastTime_1;
uint32_t Settime_1 = 200000;

uint32_t lastTime_2;
uint32_t Settime_2 = 15000;


void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef* htim) {
	if(htim -> Instance == TIM3) {
		count++;
	}
}


int main(void) {
    HAL_TIM_Base_Start_IT(&htim3);

    while(1) {
        // Task 1
        if((count - lastTime_1) >= Settime_1) {
            // Your program task
            lastTime_1 = count;
	    }

        // Task 2
        if((count - lastTime_2) >= Settime_2) {
            // Your program task
            lastTime_2 = count;
	    }
    }
}
``` 