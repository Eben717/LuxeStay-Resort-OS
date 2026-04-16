<template>
  <div class="app-layout">
    <!-- Sidebar -->
    <aside class="sidebar glass-panel">
      <div class="logo">
        <i class="ri-hotel-fill"></i>
        <span>LuxeStay</span>
      </div>
      <ul class="nav-menu">
        <li class="nav-item active">
          <i class="ri-dashboard-line"></i> Dashboard
        </li>
        <li class="nav-item">
          <i class="ri-calendar-check-line"></i> Reservations
        </li>
        <li class="nav-item">
          <i class="ri-user-star-line"></i> Guests
        </li>
        <li class="nav-item">
          <i class="ri-brush-line"></i> Housekeeping
        </li>
        <li class="nav-item">
          <i class="ri-settings-4-line"></i> Settings
        </li>
      </ul>
    </aside>

    <!-- Main Content -->
    <main class="main-content">
      <!-- Header -->
      <header class="header glass-panel">
        <div class="header-search">
          <i class="ri-search-line"></i>
          <input type="text" placeholder="Search guests, rooms, bookings..." />
        </div>
        <div class="user-profile">
          <i class="ri-notification-3-line" style="font-size: 1.25rem; color: var(--text-muted)"></i>
          <img src="https://images.unsplash.com/photo-1560250097-0b93528c311a?ixlib=rb-4.0.3&auto=format&fit=crop&w=150&q=80" alt="Admin" class="avatar" />
        </div>
      </header>

      <!-- Dashboard KPIs -->
      <div class="dashboard-grid">
        <div class="kpi-card glass-panel">
          <div class="kpi-header">
            <span>Occupancy Rate</span>
            <div class="kpi-icon"><i class="ri-key-line"></i></div>
          </div>
          <div class="kpi-value">92%</div>
          <div class="kpi-trend"><i class="ri-arrow-up-line"></i> +4.5% vs last week</div>
        </div>

        <div class="kpi-card glass-panel">
          <div class="kpi-header">
            <span>Today's Revenue</span>
            <div class="kpi-icon"><i class="ri-money-dollar-circle-line"></i></div>
          </div>
          <div class="kpi-value">$24,500</div>
          <div class="kpi-trend"><i class="ri-arrow-up-line"></i> +12% vs last week</div>
        </div>

        <div class="kpi-card glass-panel">
          <div class="kpi-header">
            <span>Pending Check-ins</span>
            <div class="kpi-icon"><i class="ri-luggage-cart-line"></i></div>
          </div>
          <div class="kpi-value">18</div>
          <div class="kpi-trend" style="color: var(--text-muted)"><i class="ri-time-line"></i> 5 arriving next hour</div>
        </div>
      </div>

      <!-- Bottom Layout for Data -->
      <div class="bottom-grid">
        <div class="panel glass-panel">
          <h3 class="panel-title">Recent Reservations (VIPs)</h3>
          <table>
            <thead>
              <tr>
                <th>Guest Name</th>
                <th>Room Type</th>
                <th>Check In</th>
                <th>Status</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td>Alexander Pierce</td>
                <td>Oceanview Suite</td>
                <td>Oct 12, 14:00</td>
                <td><span class="status-badge status-confirmed">Confirmed</span></td>
              </tr>
              <tr>
                <td>Sophia Laurent</td>
                <td>Presidential Villa</td>
                <td>Oct 12, 16:30</td>
                <td><span class="status-badge status-pending">Pending</span></td>
              </tr>
              <tr>
                <td>James Kensington</td>
                <td>Deluxe King</td>
                <td>Oct 13, 11:00</td>
                <td><span class="status-badge status-confirmed">Confirmed</span></td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="panel glass-panel">
          <h3 class="panel-title">Quick Actions</h3>
          <div style="display: flex; flex-direction: column; gap: 1rem;">
            <button style="background: var(--primary-gold); color: #000; border: none; padding: 1rem; border-radius: 12px; font-weight: 600; cursor: pointer; display: flex; align-items: center; justify-content: center; gap: 0.5rem;">
              <i class="ri-add-line"></i> New Booking
            </button>
            <button style="background: rgba(255,255,255,0.05); color: white; border: 1px solid var(--glass-border); padding: 1rem; border-radius: 12px; font-weight: 600; cursor: pointer; display: flex; align-items: center; justify-content: center; gap: 0.5rem;">
              <i class="ri-qr-code-line"></i> Issue Digital Key
            </button>
            <button style="background: rgba(255,255,255,0.05); color: white; border: 1px solid var(--glass-border); padding: 1rem; border-radius: 12px; font-weight: 600; cursor: pointer; display: flex; align-items: center; justify-content: center; gap: 0.5rem;">
              <i class="ri-magic-line"></i> Auto-Assign Rooms
            </button>
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup>
</script>
