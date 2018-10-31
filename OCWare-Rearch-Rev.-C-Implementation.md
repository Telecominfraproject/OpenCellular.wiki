This document outlines the implementation specific details regarding the rev. C Connect-1 boards.

# Connectivity Diagram
Before deciding which interfaces and drivers are required for a given system, we need to know everything that the microcontroller is capable of communicating with. Below is the Tiva connectivity diagram for Connect-1 rev. C:
[[images/rearch/tiva-connetivity.png]]

# SW Block Diagram
From here, we can piece together what the general information flow looks like for each end-device (and thus, what its hardware configuration looks like):
[[images/rearch/sw-block-full.png]]

# Hardware Configuration File
With these two pieces of information, we can form what the final configuration file looks like.

**NOTE**: this is a very early draft - there are lots of things missing from this config, namely the intermediate device configurations (IO expanders, switches, i2c to uart chips). It also isn't really commented - it's probably useful to but board-specific comments in this file to make it easier to locate specific device configuration settings.

```C
GpioPort fe_io_ch1_gain = {
    .fn_table = GpioPort_PCA9557,
    .cfg = &(PCA9557_cfg){
        .i2c_dev   = { I2C_2, 0xff },
        .pin_reset = {} // Don't know yet
    }
}

SystemConfig cfg[] = {
    [OC_SS_PWR] = &(PwrCfg){
        .leadacid_cfg = {
            .temp_sens_cfg = {
                .fn_tbl = TempSens_SE98ATP,
                .cfg = &(SE98ATP_cfg){
                    .i2c_dev   = { I2C_1, 0xff },
                    .pin_alert = { gbc_io_2, GPIO_4 },
                }
            },
            .LTC4015_cfg = {
                .i2c_dev      = { I2C_X, 0xff },
                .pin_mppt     = { tiva_io, GPIO_P0 },
                .pin_smbalert = { tiva_io, GPIO_M3 },
            }
        },
        .lion_cfg = {
            .temp_sens_cfg = {
                .fn_tbl = TempSens_SE98ATP,
                .cfg = &(SE98ATP_cfg){
                    .i2c_dev   = { I2C_1, 0xff },
                    .pin_alert = { gbc_io_2, GPIO_7 },
                }
            },
            .LTC4015_cfg = {
                .i2c_dev      = { I2C_X, 0xff },
                .pin_mppt     = { tiva_io, GPIO_M2 },
                .pin_smbAlert = { tiva_io, GPIO_M0 },
            }
        },
        .poe_cfg = {
            .pse_cfg = { // TODO: did I miss powergood?
                .i2c_dev   = { I2C_8, 0xff },
                .pin_irq   = { tiva_io, GPIO_L2 },
                .pin_reset = { tiva_io, GPIO_D2 },
            }
            .pd_cfg = {
                .pin_t2p      = { tiva_io, GPIO_J0 },
                .pin_pwrGd    = { tiva_io, GPIO_N0 },
                .pin_override = { tiva_io, GPIO_Q2 },
            },
        },
        .source_cfg = {
            .pin_ext_present = { gbc_io_2, GPIO_12 },
            .pin_int_present = { gbc_io_2, GPIO_11 },
            .pin_poe_present = { tiva_io, GPIO_L5 },
            .pin_aux_present = {} // Which device do we get this from?
            // TODO: how do we know which source is primary?
        }
    },
    
    [OC_SS_BMS] = &(BmsCfg){
        .temp_sens_cfg = {
            .fn_tbl = TempSens_SE98ATP,
            .cfg = &(SE98ATP_cfg){
                .i2c_dev   = { I2C_1, 0xff },
                .pin_alert = { gbc_io_2, GPIO_5 },
            }
        }
        .power_sens_3_3v_cfg = {
            .fn_tbl = PowerSens_INA226,
            .cfg = &(INA226_cfg){
                .i2c_dev   = { I2C_7, 0xff },
                .pin_alert = { tiva_io, GPIO_H3 },
            }
        },
        .power_sens_12v_cfg = {
            .fn_tbl = PowerSens_INA226,
            .cfg = &(INA226_cfg){
                .i2c_dev   = { I2C_6, 0xff },
                .pin_alert = { tiva_io, GPIO_H3 },
            }
        },
    },
    
    [OC_SS_HCI] = &(HciCfg){
        {
            .fn_table = HCI_led,
            .cfg = &(HciLedCfg){
                // LED mapping goes here
            }
        },
        {
            .fn_table = HCI_busser,
            .cfg = &(HciBuzzerCfg){
                .pin_on = { gbc_io, GPIO_10 },
            }
        },
        {}, // NULL-terminated list (alternative is to have 'count' variable, but this makes for fewer things to track) 
    },
    
    [OC_SS_ETH_SWT] = &(EthSwCfg){
        .pin_irq   = { gbc_io_2, GPIO_14 },
        .pin_reset = { tiva_io, GPIO_M5 },
        
        .mdio_cfg = {
            .pin_mdc  = { tiva_io, GPIO_C6 }, // TODO: due to timing requirements, this possibly needs to be Tiva-specific 
                                             // (i.e. not use GPIO I/F)
            .pin_mdio = { tiva_io, GPIO_C7 },
        }
    },
    
    [OC_SS_OBC] = &(ObcCfg){
        .fn_table = iridium_fn_table,
        .cfg = (Iridium_Cfg) {
            .uart         = UART1,
            .pin_reset    = { sync_io, GPIO_2 },
            .pin_nw_avail = { sync_io, GPIO_3 }
        }
    },

    [OC_SS_GPP] = &(GppCfg){
        .ebmp_cfg = { // TODO: no idea which pins do what
            .pin1 = {},
            .pin2 = {},
        },
        .intel_cfg = {
            .power_sens_cfg = {
                .fn_tbl = PowerSens_INA226,
                .cfg = &(INA226_cfg){
                    .i2c_dev   = { I2C_6, 0xff },
                    .pin_alert = { tiva_io, GPIO_J1 },
                }
            },
            .temp_sens_1_cfg = {
                .fn_tbl = TempSens_SE98ATP,
                .cfg = &(SE98ATP_cfg){
                    .i2c_dev   = { I2C_1, 0xff },
                    .pin_alert = { gbc_io_2, GPIO_6 },
                }
            },
            .temp_sens_2_cfg = {
                .fn_tbl = TempSens_SE98ATP,
                .cfg = &(SE98ATP_cfg){
                    .i2c_dev   = { I2C_1, 0xff },
                    .pin_alert = { gbc_io_2, GPIO_8 },
                }
            }
        }
        .msata_cfg = {
            .pin_das = { tiva_io, GPIO_Q1 }
            .pin_reset = {} // Don't know yet
            .power_sens_cfg = {
                .fn_tbl = PowerSens_INA226,
                .cfg = &(INA226_cfg){
                    .i2c_dev   = { I2C_6, 0xff },
                    .pin_alert = { tiva_io, GPIO_J1 },
                }
            },
        }
    },
    
    [OC_SS_SDR] = &(SdrCfg){
        .temp_sens_cfg = {
            .fn_tbl = TempSens_ADT7481,
            .cfg = &(ADT7481_cfg){
                .i2c_dev   = { I2C_3, 0xff },
                .pin_alert = { tiva_io, GPIO_N1 },
            }
        }
        .power_sens_cfg = {
            .fn_tbl = PowerSens_INA226,
            .cfg = &(INA226_cfg){
                .i2c_dev   = { I2C_3, 0xff },
                .pin_alert = { tiva_io, GPIO_N1 },
            }
        },
        .ad9508_clk_fanout_cfg = { // I don't actually know what this is - needs better name though
            .i2c_dev   = { I2C_3, 0xff },
            .pin_reset = {}, // Don't know yet
        },
        .eeprom_cfg = {
            .i2c_dev = { I2C_3, 0xff },
            .pin_wp  = { sdr_io_2, GPIO_0 },
        },
        .pin_fx3_reset = { sdr_io_1, GPIO_0 },
    },
    
    [OC_SS_RF] = &(FeCfg){
        .eeprom_cfg = {
            .i2c_dev = { I2C_4, 0xff },
            .pin_wp  = { fe_io_ch1_lna , GPIO_0 },
        },
        
        .wd_cfg = { // LMV7231 hex comparator
            .pin_aosel = { fe_io_wd, GPIO_0 },
            .pin_co1   = { fe_io_wd, GPIO_7 },
            .pin_co2   = { fe_io_wd, GPIO_6 },
            .pin_co3   = { fe_io_wd, GPIO_5 },
            .pin_co4   = { fe_io_wd, GPIO_4 },
            .pin_co5   = { fe_io_wd, GPIO_3 },
            .pin_co6   = { fe_io_wd, GPIO_2 },
        }
        
        .ch1_cfg = {
            .gain_att_cfg = { // DAT-xxR5A driver
                .pin_latch = { fe_io_ch1_gain, GPIO_7 },
                .pin_c05   = { fe_io_ch1_gain, GPIO_2 },
                .pin_c1    = { fe_io_ch1_gain, GPIO_3 },
                .pin_c2    = { fe_io_ch1_gain, GPIO_4 },
                .pin_c4    = { fe_io_ch1_gain, GPIO_5 },
                .pin_c8    = { fe_io_ch1_gain, GPIO_6 },
                .pin_c16   = { fe_io_ch1_gain, GPIO_1 },
            },
            .lna_att_cfg = { // DAT-xxR5A driver
                .pin_latch = { fe_io_ch1_lna, GPIO_7 },
                .pin_c05   = { fe_io_ch1_lna, GPIO_2 },
                .pin_c1    = { fe_io_ch1_lna, GPIO_3 },
                .pin_c2    = { fe_io_ch1_lna, GPIO_4 },
                .pin_c4    = { fe_io_ch1_lna, GPIO_5 },
                .pin_c8    = { fe_io_ch1_lna, GPIO_6 },
            },
            .temp_sens_cfg = {
                .fn_tbl = TempSens_ADT7481,
                .cfg = &(ADT7481_cfg){
                    .i2c_dev   = { I2C_4, 0xff },
                    .pin_alert = { tiva_io, GPIO_M4 },
                }
            },
            .power_sens_cfg = {
                .fn_tbl = PowerSens_INA226,
                .cfg = &(INA226_cfg){
                    .i2c_dev   = { I2C_4, 0xff },
                    .pin_alert = { tiva_io, GPIO_M4 },
                }
            },
            .pin_hbpa_en = { fe_io_ch2_lna, GPIO_1 },
            // TODO: RF-DET
        },
        
        .ch2_cfg = {
            .gain_att_cfg = { // DAT-xxR5A driver
                .pin_latch = { fe_io_ch2_gain, GPIO_7 },
                .pin_c05   = { fe_io_ch2_gain, GPIO_2 },
                .pin_c1    = { fe_io_ch2_gain, GPIO_3 },
                .pin_c2    = { fe_io_ch2_gain, GPIO_4 },
                .pin_c4    = { fe_io_ch2_gain, GPIO_5 },
                .pin_c8    = { fe_io_ch2_gain, GPIO_6 },
                .pin_c16   = { fe_io_ch2_gain, GPIO_1 },
            },
            .lna_att_cfg = { // DAT-xxR5A driver
                .pin_latch = { fe_io_ch2_lna, GPIO_7 },
                .pin_c05   = { fe_io_ch2_lna, GPIO_2 },
                .pin_c1    = { fe_io_ch2_lna, GPIO_3 },
                .pin_c2    = { fe_io_ch2_lna, GPIO_4 },
                .pin_c4    = { fe_io_ch2_lna, GPIO_5 },
                .pin_c8    = { fe_io_ch2_lna, GPIO_6 },
            },
            .temp_sens_cfg = {
                .fn_tbl = TempSens_ADT7481,
                .cfg = &(ADT7481_cfg){
                    .i2c_dev   = { I2C_4, 0xff },
                    .pin_alert = { tiva_io, GPIO_M4 },
                }
            },
            .power_sens_cfg = {
                .fn_tbl = PowerSens_INA226,
                .cfg = &(INA226_cfg){
                    .i2c_dev   = { I2C_4, 0xff },
                    .pin_alert = { tiva_io, GPIO_M4 },
                }
            },
            .pin_hbpa_en = { fe_io_wd, GPIO_1 },
            // TODO: RF-DET
        }
    },
    
    [OC_SS_SYNC] = &(SyncCfg){
        .lte_lite_cfg = {
            .uart_gps           = UARTX,
            .uart_cpu           = UARTX,
            .pin_survey_active  = {}, // Not actually hooked up
            .pin_warmup_train   = { sync_io, GPIO_1 },
            .pin_phase_lock     = { sync_io, GPIO_4 },
            .pin_lock_ok        = { sync_io, GPIO_5 },
            .pin_alarm          = { sync_io, GPIO_6 },
            .pin_init_survey    = { sync_io, GPIO_10 },
            .pin_reset          = { something }, // Need to figure this one out
        },
        .temp_sens_cfg = {
            .fn_tbl = TempSens_ADT7481,
            .cfg = &(ADT7481_cfg){
                .i2c_dev   = { I2C_7, 0xff },
                .pin_alert = { sync_io, GPIO_8 },
            }
        }
        // TODO: how do we deal with LDO that affects multiple subsystems? Maybe have a power management interface?
    },
    
    [OC_SS_TEST_MODULE] = &(TestModCfg){
        .g510_cfg = {
            .uart    = UART4,
            .pin_en  = { gbc_io_1, GPIO_2 },
            .pin_sim = { gbc_io_1, GPIO_0 }, // Not sure if this is correct place
            .pin_pwr = { gbc_io_1, GPIO_1 }, // Not sure if this is correct place
        },
        .pin_ant_sw = { fe_io_ch1_lna, GPIO_1 },
    },
    
    [OC_SS_WD] = &(WdCfg){
        // No idea what this is
    },
}
```