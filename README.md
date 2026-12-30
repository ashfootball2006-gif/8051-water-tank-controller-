# 8051-water-tank-controller-
Embedded C firmware for an AT89S52 (8051) automatic water tank level controller with 16x2 LCD status display and sensor fault detection.

#include <reg52.h>

/* 16x2 LCD Control Pins (Data bus on Port 2) */
sbit RS = P3^0;
sbit EN = P3^1;

/* Output Actuators (Active-High via Transistor/Relay Driver) */
sbit PUMP_RELAY = P3^2;
sbit BUZZER     = P3^3;

/* Water Level Probes (Active-Low: 0 = Submerged, 1 = Dry) */
sbit PROBE_LOW  = P1^0;
sbit PROBE_MID  = P1^1;
sbit PROBE_HIGH = P1^2;

void delay_ms(unsigned int ms) {
    unsigned int i, j;
    for (i = 0; i < ms; i++) {
        for (j = 0; j < 127; j++);
    }
}

void lcd_cmd(unsigned char cmd) {
    P2 = cmd;
    RS = 0;
    EN = 1;
    delay_ms(2);
    EN = 0;
}

void lcd_data(unsigned char dat) {
    P2 = dat;
    RS = 1;
    EN = 1;
    delay_ms(2);
    EN = 0;
}

void lcd_string(char *str) {
    while (*str) {
        lcd_data(*str++);
    }
}

void lcd_init(void) {
    delay_ms(20);
    lcd_cmd(0x38); /* 8-bit mode, 2 lines, 5x7 font */
    lcd_cmd(0x0C); /* Display ON, cursor OFF */
    lcd_cmd(0x06); /* Auto-increment cursor */
    lcd_cmd(0x01); /* Clear display */
    delay_ms(5);
}

void update_display(char *level_text, bit pump_on) {
    lcd_cmd(0x80);
    lcd_string("LEVEL: ");
    lcd_string(level_text);

    lcd_cmd(0xC0);
    if (pump_on) {
        lcd_string("PUMP : ON       ");
    } else {
        lcd_string("PUMP : OFF      ");
    }
}

void main(void) {
    bit low_wet, mid_wet, high_wet;
    bit pump_state = 0;

    /* Configure Port 1 as input and outputs OFF initially */
    P1 = 0xFF;
    PUMP_RELAY = 0;
    BUZZER = 0;

    lcd_init();
    lcd_cmd(0x80);
    lcd_string("WATER CONTROLLER");
    lcd_cmd(0xC0);
    lcd_string("AT89S52 READY   ");
    delay_ms(1500);
    lcd_cmd(0x01);

    while (1) {
        low_wet  = (PROBE_LOW == 0);
        mid_wet  = (PROBE_MID == 0);
        high_wet = (PROBE_HIGH == 0);

        /* Detect impossible probe combinations (open/disconnected lower probe) */
        if ((high_wet && (!mid_wet || !low_wet)) || (mid_wet && !low_wet)) {
            pump_state = 0;
            PUMP_RELAY = 0;
            BUZZER = 1;
            update_display("FAULT    ", 0);
        } else {
            BUZZER = 0;

            if (!low_wet && !mid_wet && !high_wet) {
                /* Tank empty: start pump */
                pump_state = 1;
                update_display("EMPTY    ", pump_state);
            } else if (low_wet && !mid_wet && !high_wet) {
                /* Maintain current pump state (hysteresis) */
                update_display("LOW      ", pump_state);
            } else if (low_wet && mid_wet && !high_wet) {
                update_display("HALF     ", pump_state);
            } else if (low_wet && mid_wet && high_wet) {
                /* Tank full: stop pump */
                pump_state = 0;
                update_display("FULL     ", pump_state);
            }

            PUMP_RELAY = pump_state;
        }

        delay_ms(300);
    }
}
