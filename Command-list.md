# Outline
* Benchmark demo has command-response functions
* Commands can monitor internal state of MCU and store setting infromation

# How to execute command-response
* Please refer to the following "serial terminal demo"
    * [link](https://github.com/renesas/rx72n-envision-kit/wiki/%E5%88%9D%E6%9C%9F%E3%83%95%E3%82%A1%E3%83%BC%E3%83%A0%E3%82%A6%E3%82%A7%E3%82%A2%E5%8B%95%E4%BD%9C%E7%A2%BA%E8%AA%8D%E6%96%B9%E6%B3%95#%E3%83%99%E3%83%B3%E3%83%81%E3%83%9E%E3%83%BC%E3%82%AF%E3%83%87%E3%83%A2bank-b%E8%B5%B7%E5%8B%95)

# Command list

|version|command|argument|function|
|-----|-----|-----|-----|
|v0.9.3|version||read version|
|v0.9.3|freertos|cpuload read|read CPU usage info from FreeRTOS|
|v0.9.3|freertos|cpuload reset|reset CPU usage info from FreeRTOS|
|v1.0.1|timezone|\<timezone\>|set timezone. format <timezone> information is in [link](https://github.com/renesas/rx72n-envision-kit/blob/88695141fc1586bd49b38700bbd6837631175939/vendors/renesas/boards/rx72n-envision-kit/aws_demos/src/smc_gen/r_sys_time_rx/r_sys_time_rx_if.h#L46) For example, inputting UTC+09:00 means Japan Standard Time.|
|v1.0.2|reset||execute software reset|