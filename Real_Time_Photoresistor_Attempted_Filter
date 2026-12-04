% Updated Code with Thomas Edler's ESP32 Board & 3D printed cover.
% Setup LED on Pin D32 
% Setup Photo-resistor on Pin D34
% Setup DHT11 Sensor on Pin D25
clc; clear; clear all;
clear ESP32
% Connect to the specific port in the parenthesis
ESP32 = arduino("/dev/tty.usbserial-0001", "ESP32-WROOM-DevKitV1");
writeDigitalPin(ESP32, 'D32', 1);   % LED on
pause(1);

% Keeps the RunTime to 60 seconds, Window to 10 Seconds, and frequency of
% reading at 40
runTime = 60;    
window  = 10;    
fs      = 40;    
% Creates new file (one new file per run)
stamp = datestr(now, 'yyyymmdd_HHMMSS');
fid = fopen(['hr_log_' stamp '.csv'], 'w');
fprintf(fid, 'time_s,hr_bpm,status\n');

% Plotting the Heart Rate
fig = figure;
ax1 = subplot(2,1,1); hold(ax1, 'on');
hPulse = plot(ax1, nan, nan, 'b');
hPeaks = plot(ax1, nan, nan, 'rv', 'MarkerFaceColor', 'r');
xlabel(ax1, 'Time (s)'); ylabel(ax1, 'Pulse signal (V)');
ax2 = subplot(2,1,2); hold(ax2, 'on');
hHR = plot(ax2, nan, nan, '-o', 'Color', [0 0.6 0], 'MarkerFaceColor', [0 0.6 0]);
xlabel(ax2, 'Time (s)'); ylabel(ax2, 'HR (bpm)');
ylim(ax2, [0 200]); xlim(ax2, [0 runTime]);

disp('Put your finger on the sensor and keep it still...');
t = [];  v = [];  hrTimes = [];  hrValues = [];
lastUpdate = 0;
T0 = tic;

while toc(T0) < runTime && ishandle(fig)
    v(end+1) = readVoltage(ESP32, 'D34');
    t(end+1) = toc(T0);

% Every second, Filter the last 10 seconds
    if t(end) > window && t(end) - lastUpdate >= 1
        lastUpdate = t(end);

        k  = t > t(end) - window;          % the last 10 seconds
        tk = t(k);  vk = v(k);
        tt = tk(1):1/fs:tk(end);           % evenly spaced times
        vv = interp1(tk, vk, tt);

        pulse = movmean(vv, 5) - movmean(vv, 60);   % smooth noise, remove drift
        pulse = pulse(fs+1:end-fs);                 % cut 1 second
        tt    = tt(fs+1:end-fs);

        % find the beats
        peaks = [];
        threshold = 0.5 * std(pulse);
        for i = 2:length(pulse)-1
            if pulse(i) > pulse(i-1) && pulse(i) >= pulse(i+1) && pulse(i) > threshold
                if isempty(peaks) || i - peaks(end) >= round(0.4*fs)
                    peaks(end+1) = i;
                end
            end
        end

        % heart rate + reliability check
        hr = 0;  status = 'NOT RELIABLE';
        if length(peaks) >= 6
            gaps = diff(tt(peaks));
            bpm = 60 / median(gaps);
            variation = std(gaps) / mean(gaps);
            if variation < 0.2 && bpm > 40 && bpm < 200
                hr = bpm;  status = 'GOOD';
            end
        end

 % Updating the plot
        hrTimes(end+1) = t(end);  hrValues(end+1) = hr;
        set(hPulse, 'XData', tt, 'YData', pulse);
        set(hPeaks, 'XData', tt(peaks), 'YData', pulse(peaks));
        set(hHR, 'XData', hrTimes, 'YData', hrValues);
        xlim(ax1, [tt(1) tt(end)]);
        if hr > 0
            title(ax1, sprintf('HR %.0f bpm - GOOD', hr));
        else
            title(ax1, 'No reliable reading yet');
        end
        drawnow;
        fprintf(fid, '%.1f,%.1f,%s\n', t(end), hr, status);
    end
end

% Finish & Shut everything down
writeDigitalPin(ESP32, 'D32', 0);    
fclose(fid);
save(['hr_run_' stamp '.mat'], 't', 'v', 'hrTimes', 'hrValues');
disp('Done. Saved the log and the raw data.');
