# London Tube Commute Display - Project Plan

## Project Overview

A real-time London Underground departure display for your Tooting to Old Street/Holborn commute, built on the same hardware platform as the train-departure-display (Raspberry Pi Zero + 256x64 OLED). This display will show live tube arrivals, journey times, and line status information specifically tailored to your daily commute routes.

### Your Commute Routes

**Home Location**: Tooting, SW17 9QQ
- **Nearest Stations**: Tooting Bec or Tooting Broadway (both Northern Line)

**Destinations**:
1. **Old Street** - Direct via Northern Line (Bank branch)
2. **Holborn** - Northern Line to interchange station, then:
   - Option A: Change at Bank → Central Line to Holborn
   - Option B: Change at Tottenham Court Road → Central Line to Holborn
   - Option C: Change at Leicester Square → Piccadilly Line to Holborn

---

## 1. Hardware Requirements

### Compatible with Existing Hardware ✓

- **Raspberry Pi**: Zero W or Zero 2 W (same as train display)
- **Display**: 2.8" SSD1322-based 256x64 SPI OLED display (same hardware)
- **Case**: Can reuse existing 3D-printed case designs
- **Power**: Standard USB power (same as current setup)
- **Connectivity**: WiFi required for API access

**No new hardware purchases needed!** This project is designed to run on your existing train departure display hardware.

---

## 2. Software Architecture

### Technology Stack

- **Language**: Python 3.11+
- **Display Library**: luma.oled (same as train display)
- **HTTP Client**: requests library
- **Deployment**: BalenaCloud (same infrastructure)
- **API**: TfL Unified API (Transport for London)

### Core Components

```
tube-commute-display/
├── src/
│   ├── main.py              # Main application loop & display rendering
│   ├── config.py            # Configuration management
│   ├── tfl_api.py           # TfL API client wrapper
│   ├── journey_planner.py   # Route and timing calculations
│   ├── display_manager.py   # Screen layout & rendering logic
│   ├── line_status.py       # Tube line status checker
│   └── fonts/               # Display fonts (reuse existing)
├── Dockerfile               # Container configuration
├── requirements.txt         # Python dependencies
├── balena.yml              # Balena deployment config
├── README.md               # Project documentation
└── case/                   # 3D printable case files (optional)
```

---

## 3. Key Features

### Phase 1: Core Functionality

1. **Live Arrivals Display**
   - Show next 3-5 Northern Line trains from your nearest station
   - Display platform, destination, and time to arrival
   - Real-time updates every 30 seconds

2. **Journey Planning**
   - Calculate journey times to Old Street and Holborn
   - Show recommended routes with interchange information
   - Display "next departure gets you there by HH:MM"

3. **Line Status Alerts**
   - Show current status of Northern, Central, and Piccadilly lines
   - Highlight delays, closures, or planned engineering works
   - Visual indicators (colors/symbols) for service status

### Phase 2: Enhanced Features

4. **Smart Station Selection**
   - Automatically choose Tooting Bec vs Tooting Broadway based on next arrival
   - Show arrivals from both stations simultaneously

5. **Time-Based Modes**
   - Morning mode: Focus on outbound journey (Tooting → Old Street/Holborn)
   - Evening mode: Focus on return journey
   - Weekend mode: Different display priorities

6. **Disruption Intelligence**
   - Alternative route suggestions during disruptions
   - Walking time estimates to nearby stations
   - Bus replacement service information

### Phase 3: Advanced Features

7. **Dual Display Support**
   - Screen 1: Your commute (e.g., to Old Street)
   - Screen 2: Savannah's commute (e.g., to Holborn)

8. **Countdown Timers**
   - "Leave in X minutes to catch the HH:MM train"
   - Walking time from home factored in

9. **Historical Patterns**
   - Learn typical journey times at different times of day
   - Adjust recommendations based on historical crowding

---

## 4. TfL API Integration

### API Registration

**Required**: Free TfL API key
- Register at: https://api-portal.tfl.gov.uk/signup
- Create subscription to "500 Requests per min" plan (free)
- Retrieve your `app_key` from Profile section

**Cost**: £0 (completely free for personal use)
**Rate Limit**: 500 requests/minute (more than sufficient)

### Key API Endpoints

#### 1. Arrival Predictions
```
GET /StopPoint/{stopPointId}/Arrivals
```
Returns real-time arrival predictions for a station.

**Example**:
```
https://api.tfl.gov.uk/StopPoint/940GZZLUTBY/Arrivals?app_key={YOUR_KEY}
```
- `940GZZLUTBY` = Tooting Broadway
- `940GZZLUTBC` = Tooting Bec

#### 2. Line Status
```
GET /Line/{lineId}/Status
```
Returns current status of a tube line.

**Example**:
```
https://api.tfl.gov.uk/Line/northern/Status?app_key={YOUR_KEY}
```

#### 3. Journey Planning
```
GET /Journey/JourneyResults/{from}/to/{to}
```
Returns journey options between two points.

**Example**:
```
https://api.tfl.gov.uk/Journey/JourneyResults/940GZZLUTBY/to/940GZZLUODS?app_key={YOUR_KEY}
```

#### 4. Stop Point Information
```
GET /StopPoint/{stopPointId}
```
Returns details about a specific station.

### Station Codes Reference

| Station | Stop Point ID | Line(s) |
|---------|---------------|---------|
| Tooting Broadway | 940GZZLUTBY | Northern |
| Tooting Bec | 940GZZLUTBC | Northern |
| Old Street | 940GZZLUODS | Northern |
| Holborn | 940GZZLUHBN | Central, Piccadilly |

### API Response Handling

- **Caching**: Cache line status for 2 minutes
- **Error Handling**: Fallback to "Service Information Unavailable"
- **Retry Logic**: Exponential backoff on API failures
- **Offline Mode**: Show last known data with timestamp

---

## 5. Display Layouts

### Single Screen Layout (256x64 pixels)

```
┌────────────────────────────────────────┐
│ TOOTING → OLD STREET        [N] 🟢     │ Row 1: Route & Line Status
├────────────────────────────────────────┤
│ Plat 1  Bank                    2 min  │ Row 2: Next train
│ Plat 1  Bank                    5 min  │ Row 3: 2nd train
│ Plat 1  Edgware                 8 min  │ Row 4: 3rd train
├────────────────────────────────────────┤
│ Journey time: 18 min  | Arrive: 08:25  │ Row 5: Journey info
└────────────────────────────────────────┘
```

### Dual Screen Layout

**Screen 1 (Old Street Commute)**:
```
┌────────────────────────────────────────┐
│ YOUR COMMUTE → OLD STREET       [N] 🟢 │
├────────────────────────────────────────┤
│ Tooting Bec        Bank           2 min│
│ Tooting Broadway   Bank           4 min│
│ Tooting Bec        Bank           7 min│
├────────────────────────────────────────┤
│ Next arrival gets you there by: 08:25  │
└────────────────────────────────────────┘
```

**Screen 2 (Holborn Commute)**:
```
┌────────────────────────────────────────┐
│ SAVANNAH → HOLBORN         [N][C] 🟢🟢 │
├────────────────────────────────────────┤
│ Tooting Bec        Bank           2 min│
│  → Change at Bank to Central Line      │
├────────────────────────────────────────┤
│ Journey: 25 min  | Arrive: 08:32       │
└────────────────────────────────────────┘
```

### Line Status Indicators

- 🟢 Good Service
- 🟡 Minor Delays
- 🟠 Severe Delays
- 🔴 Part Closure
- ⚫ Suspended
- 🔧 Planned Closure

---

## 6. Configuration Options

All configuration via environment variables (balenaCloud dashboard):

### Required Configuration

| Variable | Description | Example |
|----------|-------------|---------|
| `TFL_API_KEY` | Your TfL API application key | `abcd1234...` |
| `HOME_STATION` | Primary home station | `940GZZLUTBY` (Tooting Broadway) |
| `SECONDARY_STATION` | Alternative home station | `940GZZLUTBC` (Tooting Bec) |

### Destination Configuration

| Variable | Description | Example |
|----------|-------------|---------|
| `DESTINATION_1` | Primary destination (your work) | `940GZZLUODS` (Old Street) |
| `DESTINATION_1_NAME` | Display name | `Old Street` |
| `DESTINATION_2` | Secondary destination (Savannah's work) | `940GZZLUHBN` (Holborn) |
| `DESTINATION_2_NAME` | Display name | `Holborn` |

### Optional Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| `REFRESH_TIME` | Seconds between updates | `30` |
| `WALKING_TIME_MINUTES` | Walking time from home to station | `5` |
| `DUAL_SCREEN` | Enable dual display mode | `False` |
| `SCREEN_ROTATION` | Display rotation (0-3) | `2` |
| `OPERATING_HOURS` | Active hours (24h format) | `6-23` |
| `SCREEN_BLANK_HOURS` | Hours to blank screen | `0-5` |
| `SHOW_ALTERNATIVE_ROUTES` | Show route options for Holborn | `True` |
| `TIME_MODE` | `morning`, `evening`, or `auto` | `auto` |
| `MAX_DEPARTURES` | Number of trains to display | `3` |
| `DEBUG` | Enable debug output | `False` |
| `TZ` | Timezone | `Europe/London` |

---

## 7. Implementation Phases

### Phase 1: MVP (Minimum Viable Product)
**Estimated Effort**: 2-3 days of development

**Deliverables**:
- [ ] Basic TfL API integration
- [ ] Display next 3 Northern Line arrivals from Tooting Broadway
- [ ] Show line status for Northern Line
- [ ] Configurable via environment variables
- [ ] Deploy to BalenaCloud
- [ ] Basic error handling

**Success Criteria**: Display shows live tube times and updates every 30 seconds

---

### Phase 2: Journey Intelligence
**Estimated Effort**: 2 days of development

**Deliverables**:
- [ ] Journey time calculations to Old Street
- [ ] Journey time calculations to Holborn (with interchange)
- [ ] Show both Tooting Bec and Tooting Broadway arrivals
- [ ] Smart station selection (recommend which station to use)
- [ ] Display estimated arrival time at destination
- [ ] Line status for Central and Piccadilly lines

**Success Criteria**: Display recommends optimal departure and shows journey times

---

### Phase 3: Advanced Features
**Estimated Effort**: 2-3 days of development

**Deliverables**:
- [ ] Dual screen support (your commute + Savannah's commute)
- [ ] Time-based modes (morning/evening)
- [ ] Disruption detection and alternative routes
- [ ] Walking time countdown ("Leave in X minutes")
- [ ] Weekend/holiday mode
- [ ] Service change announcements

**Success Criteria**: Display adapts to context and provides actionable travel advice

---

## 8. Testing Plan

### Unit Tests
- TfL API client functions
- Journey time calculations
- Configuration parsing
- Time-based mode switching

### Integration Tests
- API error handling (network failures, rate limits)
- Display rendering with various data states
- Multi-station arrival merging
- Timezone handling

### User Acceptance Tests
1. **Morning commute scenario**: Verify correct trains shown for 8am departure
2. **Evening return scenario**: Verify correct reverse journey information
3. **Disruption scenario**: Test display during service interruptions
4. **Weekend scenario**: Verify appropriate display behavior
5. **Dual screen scenario**: Both displays show correct information

### Performance Tests
- API response time monitoring
- Display refresh rate consistency
- Memory usage over 24 hours
- CPU temperature monitoring

---

## 9. Technology Dependencies

### Python Libraries

```
# requirements.txt
luma.oled==3.12.0      # OLED display driver
requests==2.31.0       # HTTP client for TfL API
python-dateutil==2.8.2 # Date/time handling
pytz==2023.3          # Timezone support
timeloop==1.0.2       # Scheduled tasks
Pillow==10.0.0        # Image processing (included with luma.oled)
```

### System Requirements

- Python 3.11+
- SPI enabled on Raspberry Pi
- Internet connectivity (WiFi)
- ~100MB storage space

---

## 10. Deployment Strategy

### BalenaCloud Deployment

1. **Create New Fleet**
   - Fleet name: `tube-commute-display`
   - Device type: `Raspberry Pi (v1/Zero/Zero W)`

2. **Configure Environment Variables**
   - Add all configuration variables via dashboard
   - Store TFL_API_KEY securely

3. **Deploy Application**
   - Option A: Deploy via GitHub integration
   - Option B: Deploy via balena CLI: `balena push tube-commute-display`

4. **Device Provisioning**
   - Flash SD card with BalenaOS
   - Insert into existing Raspberry Pi Zero
   - Device auto-updates from fleet

### Repository Structure

**Recommended**: Create new repository separate from train-departure-display

```
Repository name: tube-commute-display
URL: https://github.com/{your-username}/tube-commute-display
```

**Rationale**: Separate repo allows:
- Independent versioning
- Different update cycles
- Easier community contributions
- Cleaner project organization

### Continuous Deployment

- Push to `main` branch → Auto-deploy to all devices in fleet
- Use `dev` branch for testing before promoting to `main`
- Tag releases: `v1.0.0`, `v1.1.0`, etc.

---

## 11. Migration from Train Display

### Easy Switching Between Projects

Since both projects use identical hardware, you can easily switch between them:

**Option 1: Separate Devices**
- Use one Pi Zero for train display
- Use another Pi Zero for tube display

**Option 2: Fleet-Based Switching**
- Move device between BalenaCloud fleets via dashboard
- Device automatically downloads new application

**Option 3: Dual-Boot (Advanced)**
- Maintain two SD cards
- Swap cards to switch between displays

---

## 12. Cost Breakdown

| Item | Cost | Notes |
|------|------|-------|
| TfL API Access | £0 | Free tier: 500 req/min |
| BalenaCloud Hosting | £0 | Free tier: up to 10 devices |
| Hardware | £0 | Reuse existing display |
| Cloud Storage/Compute | £0 | All runs on device |
| **Total** | **£0** | Completely free! |

---

## 13. Future Enhancements

### Potential Features (Post-MVP)

1. **Web Dashboard**
   - View display remotely via web interface
   - Historical journey time analytics
   - Service disruption history

2. **Mobile Notifications**
   - Push notifications for severe delays
   - "Time to leave" alerts
   - Integration with phone calendar

3. **Weather Integration**
   - Show weather at destination
   - Adjust walking time for rain

4. **Crowding Information**
   - Use TfL crowding data API
   - Suggest less crowded trains

5. **Integration with Other Services**
   - Citymapper API for alternative routes
   - National Rail for overground alternatives
   - Santander Cycles availability

6. **Voice Announcements**
   - Text-to-speech for service updates
   - USB speaker support

---

## 14. Risk Assessment & Mitigation

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|------------|
| TfL API rate limiting | High | Low | Cache responses, implement exponential backoff |
| API key exposure | Medium | Medium | Use environment variables, never commit to git |
| WiFi connectivity loss | High | Medium | Display cached data, show "offline" indicator |
| Incorrect journey advice | High | Low | Always show alternative routes, user can verify |
| Display hardware failure | Medium | Low | Reuse proven hardware from train display |
| API changes/deprecation | Medium | Low | Monitor TfL API announcements, version pinning |

---

## 15. Success Metrics

### Technical Metrics
- [ ] 99% uptime over 30 days
- [ ] <500ms average API response time
- [ ] <2 second display refresh time
- [ ] <60°C average CPU temperature

### User Experience Metrics
- [ ] Accurate arrival predictions (within 1 minute)
- [ ] Helpful journey recommendations
- [ ] Clear, readable display text
- [ ] Reliable service status alerts

### Business Metrics
- [ ] Zero cost operation
- [ ] Minimal maintenance required (<1 hour/month)
- [ ] Successful deployments across multiple devices

---

## 16. Documentation Requirements

### User Documentation
- [ ] Quick start guide
- [ ] Configuration reference
- [ ] Troubleshooting guide
- [ ] FAQ

### Developer Documentation
- [ ] API integration guide
- [ ] Code architecture overview
- [ ] Contributing guidelines
- [ ] Testing procedures

### Deployment Documentation
- [ ] BalenaCloud setup guide
- [ ] Hardware assembly instructions (reference train display)
- [ ] Environment variable configuration
- [ ] Update and maintenance procedures

---

## 17. Next Steps

### Immediate Actions

1. **Create New Repository**
   ```bash
   git init tube-commute-display
   cd tube-commute-display
   git branch -M main
   ```

2. **Register for TfL API Key**
   - Visit: https://api-portal.tfl.gov.uk/signup
   - Create account and get your `app_key`
   - Save securely for configuration

3. **Set Up BalenaCloud Fleet**
   - Create new fleet: `tube-commute-display`
   - Configure device type: Raspberry Pi Zero

4. **Begin Phase 1 Development**
   - Set up project structure
   - Implement basic TfL API client
   - Create simple arrival display
   - Test on existing hardware

### Timeline Estimate

- **Week 1**: Setup, API integration, basic display (Phase 1)
- **Week 2**: Journey planning, multi-station support (Phase 2)
- **Week 3**: Dual screen, advanced features (Phase 3)
- **Week 4**: Testing, documentation, deployment

---

## 18. Contact & Support

### TfL API Support
- **Forum**: https://techforum.tfl.gov.uk/
- **Documentation**: https://tfl.gov.uk/info-for/open-data-users/api-documentation
- **Email**: Open Data team via forum

### Community Resources
- Existing train-departure-display community
- BalenaCloud forums
- Raspberry Pi community forums

---

## Conclusion

This project will transform your existing train departure display hardware into a tailored London Tube commute companion. By leveraging the free TfL API and proven hardware platform, you'll have a zero-cost, real-time journey assistant for your daily Tooting to Old Street/Holborn commute.

The phased approach allows you to start simple (showing arrivals) and progressively add intelligence (journey planning, disruption handling, dual screens). The result will be a practical, useful tool that helps you optimize your daily commute.

**Ready to start building? Let's create your new repository and begin Phase 1!**

---

## Appendix A: TfL API Examples

### Example 1: Get Arrivals at Tooting Broadway

**Request**:
```bash
curl "https://api.tfl.gov.uk/StopPoint/940GZZLUTBY/Arrivals?app_key=YOUR_KEY"
```

**Response** (simplified):
```json
[
  {
    "stationName": "Tooting Broadway Underground Station",
    "platformName": "Northbound - Platform 1",
    "destinationName": "High Barnet",
    "towards": "Bank",
    "expectedArrival": "2025-12-15T08:15:30Z",
    "timeToStation": 120,
    "lineName": "Northern",
    "lineId": "northern"
  }
]
```

### Example 2: Get Northern Line Status

**Request**:
```bash
curl "https://api.tfl.gov.uk/Line/northern/Status?app_key=YOUR_KEY"
```

**Response**:
```json
[
  {
    "id": "northern",
    "name": "Northern",
    "lineStatuses": [
      {
        "statusSeverity": 10,
        "statusSeverityDescription": "Good Service"
      }
    ]
  }
]
```

### Example 3: Journey from Tooting to Old Street

**Request**:
```bash
curl "https://api.tfl.gov.uk/Journey/JourneyResults/940GZZLUTBY/to/940GZZLUODS?app_key=YOUR_KEY"
```

**Response**: Returns detailed journey options with duration, interchange info, and walking times.

---

## Appendix B: Station Reference Guide

### Your Key Stations

#### Tooting Broadway
- **Code**: `940GZZLUTBY`
- **Lines**: Northern (Morden branch)
- **Platforms**: 2 (Northbound/Southbound)
- **Distance from SW17 9QQ**: ~0.3 miles

#### Tooting Bec
- **Code**: `940GZZLUTBC`
- **Lines**: Northern (Morden branch)
- **Platforms**: 2 (Northbound/Southbound)
- **Distance from SW17 9QQ**: ~0.4 miles

#### Old Street
- **Code**: `940GZZLUODS`
- **Lines**: Northern (Bank branch)
- **Platforms**: 2
- **Typical journey from Tooting**: 15-20 mins

#### Holborn
- **Code**: `940GZZLUHBN`
- **Lines**: Central, Piccadilly
- **Platforms**: 4
- **Typical journey from Tooting**: 25-30 mins (with interchange)

### Interchange Stations

For Tooting → Holborn journeys:

1. **Bank** (`940GZZLUBNK`)
   - Northern to Central Line
   - Typical interchange: 3-5 mins

2. **Tottenham Court Road** (`940GZZLUTCR`)
   - Northern to Central Line
   - Typical interchange: 2-3 mins

3. **Leicester Square** (`940GZZLULSQ`)
   - Northern to Piccadilly Line
   - Typical interchange: 2-3 mins

---

*End of Project Plan*
