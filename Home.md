# Programmer guide

[SCPI commands and LabVIEW driver blocks](https://community.element14.com/technologies/test-and-measurement/b/blog/posts/pst-program-the-pico-scpi-labtool) are documented on element14 community.
![image](https://github.com/jancumps/pico_scpi_usbtmc_labtool/assets/5400863/63deaa03-be4c-4276-925c-e9a5601f88d1)

# SCPI Function Reference

## GPIO Out

```scpi
DIGI:OUT# 0|1
DIGI:OUT#?
```

| OUT# | GPIO | Pico Pin                                                                |
|------|------|-------------------------------------------------------------------------|
| 0    | GP22 | 29 (LED on [pico-eurocard](https://github.com/shabaz123/pico-eurocard)) |
| 1    | GP14 | 19                                                                      |
| 2    | GP15 | 20                                                                      |

## GPIO In

```scpi
DIGI:INP#?
```

| INP#  | GPIO  | Pico Pin                     |
|-------|-------|------------------------------|
| 0     | GP20  | 26                           |
| 1     | GP21  | 27                           |
| 2     | GP27  | 32 (button on pico-eurocard) |

## ADC

```scpi
ANA:INP#:RAW?
```

| INP# | GPIO      | Pico Pin |
|------|-----------|----------|
| 0    | ADC0/GP26 | 31       |
| 1    | ADC2/GP28 | 34       |

## High Definition ADC (16 bit ADS1115)

```scpi
ANA:HIRES:INP#:RAW?
```

| INP# | Signal | ADS1115 Pin/Pad |
|------|--------|-----------------|
| 0    | AIN0   | 4               |
| 1    | AIN1   | 5               |
| 2    | AIN2   | 6               |
| 3    | AIN3   | 7               |

## PWM

```scpi
ANA:OUTP#:RAW <0:4095>
ANA:OUTP#:RAW?
```

| OUT#  | GPIO  | Pico Pin |
|-------|-------|----------|
| 0     | GP16  | 21       |
| 1     | GP17  | 22       |
| 2     | GP18  | 24       |

# SCPI reference: device specific registers

## Digital Onput:

```scpi
STATus:OPERation:DIGItal:INPut:CONDition?
STATus:OPERation:DIGItal:INPut:PTRansition
STATus:OPERation:DIGItal:INPut:PTRansition?
STATus:OPERation:DIGItal:INPut:NTRansition
STATus:OPERation:DIGItal:INPut:NTRansition?
STATus:OPERation:DIGItal:INPut:EVENt?
STATus:OPERation:DIGItal:INPut:ENABle
STATus:OPERation:DIGItal:INPut:ENABle?  
```

| OUT# | GPIO | Pico Pin                     |
|------|------|------------------------------|
| 0    | GP20 | 26                           |
| 1    | GP21 | 27                           |
| 2    | GP27 | 32 (button on pico-eurocard) |

fanout: OPER[0]  

# Contributing

Check the [project backlog](https://github.com/users/jancumps/projects/4) for pending work.

## Branches

- maintenance branch: main
- development branch for next release: development

Both branches can be updated with pull requests from this repository or (preferred) your personal fork.  
When working on a new feature, base the feature branch in your fork on the development branch for the next release, and create pull request that targets this repository's development branch.  
When working on a bug fix, base the feature branch in your fork on the maintenance branch main, and create pull request that targets this repository's main.  
[Sync your fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork) often. Also before starting a feature or creating a pull request.  
