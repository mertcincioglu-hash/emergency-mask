import React, { useState } from 'react';
import { StyleSheet, Text, View, ScrollView, TouchableOpacity, SafeAreaView, StatusBar } from 'react-native';
import { Shield, Users, Layers, Activity, AlertTriangle, CheckCircle2, Battery, MapPin } from 'lucide-react-native';

// Simüle edilmiş otel maske ve oda verileri
const initialMaskData = [
  { id: 'MSK-402', room: 'Oda 402', floor: 4, status: 'Active', pulse: 92, battery: 88, userStatus: 'Trapped', oxygen: 74 },
  { id: 'MSK-405', room: 'Oda 405', floor: 4, status: 'Active', pulse: 78, battery: 95, userStatus: 'Moving', oxygen: 82 },
  { id: 'MSK-312', room: 'Oda 312', floor: 3, status: 'Active', pulse: 110, battery: 45, userStatus: 'Critical', oxygen: 41 },
  { id: 'MSK-315', room: 'Oda 315', floor: 3, status: 'Standby', pulse: 0, battery: 99, userStatus: 'Safe', oxygen: 100 },
];

export default function App() {
  const [selectedFloor, setSelectedFloor] = useState<number | null>(null);
  const [masks, setMasks] = useState(initialMaskData);

  // Filtrelenmiş maskeler
  const filteredMasks = selectedFloor 
    ? masks.filter(m => m.floor === selectedFloor) 
    : masks;

  return (
    <SafeAreaView style={styles.container}>
      <StatusBar barStyle="light-content" />
      
      {/* HEADER / ÜST BAR */}
      <View style={styles.header}>
        <View style={styles.headerBrand}>
          <Shield color="#00FF44" size={28} strokeWidth={2.5} />
          <View style={{ marginLeft: 10 }}>
            <Text style={styles.brandText}>AERO-SHELL</Text>
            <Text style={styles.subtitleText}>RESCUE COMMAND CENTER</Text>
          </View>
        </View>
        <View style={styles.liveBadge}>
          <View style={styles.pulseDot} />
          <Text style={styles.liveText}>LIVE</Text>
        </View>
      </View>

      {/* OPERASYON ÖZETİ (KPIs) */}
      <View style={styles.statsContainer}>
        <View style={styles.statCard}>
          <Users color="#FFFFFF" size={20} />
          <Text style={styles.statNumber}>{masks.filter(m => m.userStatus !== 'Safe').length}</Text>
          <Text style={styles.statLabel}>İçerideki Kişi</Text>
        </View>
        <View style={styles.statCardActive}>
          <Activity color="#00FF44" size={20} />
          <Text style={[styles.statNumber, { color: '#00FF44' }]}>
            {masks.filter(m => m.status === 'Active').length}
          </Text>
          <Text style={styles.statLabel}>Aktif Maske</Text>
        </View>
        <View style={styles.statCardAlert}>
          <AlertTriangle color="#EF4444" size={20} />
          <Text style={[styles.statNumber, { color: '#EF4444' }]}>
            {masks.filter(m => m.userStatus === 'Critical').length}
          </Text>
          <Text style={styles.statLabel}>Kritik Durum</Text>
        </View>
      </View>

      {/* KAT FİLTRESİ */}
      <View style={{ paddingHorizontal: 20, marginBottom: 15 }}>
        <Text style={styles.sectionTitle}>Kat Seçimi</Text>
        <ScrollView horizontal showsHorizontalScrollIndicator={false} contentContainerStyle={styles.floorNav}>
          <TouchableOpacity 
            style={[styles.floorButton, selectedFloor === null && styles.floorButtonActive]}
            onPress={() => setSelectedFloor(null)}
          >
            <Text style={[styles.floorButtonText, selectedFloor === null && styles.floorButtonTextActive]}>Tüm Katlar</Text>
          </TouchableOpacity>
          {[4, 3, 2, 1].map((floor) => (
            <TouchableOpacity 
              key={floor}
              style={[styles.floorButton, selectedFloor === floor && styles.floorButtonActive]}
              onPress={() => setSelectedFloor(floor)}
            >
              <Text style={[styles.floorButtonText, selectedFloor === floor && styles.floorButtonTextActive]}>{floor}. Kat</Text>
            </TouchableOpacity>
          ))}
        </ScrollView>
      </View>

      {/* AKTİF SİNYAL VE MASKE LİSTESİ */}
      <ScrollView style={{ flex: 1, paddingHorizontal: 20 }}>
        <Text style={styles.sectionTitle}>Anlık Konum ve Maske Verileri</Text>
        
        {filteredMasks.map((mask) => (
          <View key={mask.id} style={styles.maskCard}>
            {/* Üst Kısım: Kimlik ve Konum */}
            <View style={styles.maskCardHeader}>
              <View style={{ flexDirection: 'row', alignItems: 'center' }}>
                <MapPin color={mask.userStatus === 'Critical' ? '#EF4444' : '#00FF44'} size={18} />
                <Text style={styles.maskId}>{mask.id} - <Text style={{ color: '#FFF' }}>{mask.room}</Text></Text>
              </View>
              
              {/* Kullanıcı Durum Etiketi */}
              <View style={[
                styles.statusBadge, 
                mask.userStatus === 'Critical' && styles.badgeCritical,
                mask.userStatus === 'Trapped' && styles.badgeTrapped,
                mask.userStatus === 'Moving' && styles.badgeMoving,
                mask.userStatus === 'Safe' && styles.badgeSafe,
              ]}>
                <Text style={styles.statusBadgeText}>{mask.userStatus.toUpperCase()}</Text>
              </View>
            </View>

            {/* Ayırıcı Çizgi */}
            <View style={styles.divider} />

            {/* Alt Kısım: AR Telemetri Verileri */}
            <View style={styles.telemetryGrid}>
              <View style={styles.telemetryItem}>
                <Activity color="#A3A3A3" size={14} />
                <Text style={styles.telemetryLabel}>Nabız</Text>
                <Text style={[styles.telemetryValue, mask.userStatus === 'Critical' && { color: '#EF4444' }]}>
                  {mask.pulse > 0 ? `${mask.pulse} bpm` : '--'}
                </Text>
              </View>

              <View style={styles.telemetryItem}>
                <Shield color="#A3A3A3" size={14} />
                <Text style={styles.telemetryLabel}>Oksijen Seviyesi</Text>
                <Text style={styles.telemetryValue}>%{mask.oxygen}</Text>
              </View>

              <View style={styles.telemetryItem}>
                <Battery color="#A3A3A3" size={14} />
                <Text style={styles.telemetryLabel}>Maske Pil</Text>
                <Text style={[styles.telemetryValue, mask.battery < 50 && { color: '#F59E0B' }]}>
                  %{mask.battery}
                </Text>
              </View>
            </View>
          </View>
        ))}
      </ScrollView>
    </SafeAreaView>
  );
}

// Aero-Shell Kimliğine Uygun Karanlık Mod ve Neon Stil Tanımlamaları
const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#0A0A0A', // Logodaki derin siyah arka plan
  },
  header: {
    flexDirection: 'row',
    justifyContent: 'between',
    alignItems: 'center',
    paddingHorizontal: 20,
    paddingVertical: 15,
    borderBottomWidth: 1,
    borderBottomColor: '#1A1A1A',
  },
  headerBrand: {
    flexDirection: 'row',
    alignItems: 'center',
    flex: 1,
  },
  brandText: {
    color: '#FFFFFF',
    fontSize: 18,
    fontWeight: '900',
    letterSpacing: 2,
    fontFamily: 'System',
  },
  subtitleText: {
    color: '#A3A3A3',
    fontSize: 9,
    letterSpacing: 1,
    marginTop: 2,
  },
  liveBadge: {
    flexDirection: 'row',
    alignItems: 'center',
    backgroundColor: '#1F1F1F',
    paddingHorizontal: 10,
    paddingVertical: 5,
    borderRadius: 6,
    borderWidth: 1,
    borderColor: '#333',
  },
  pulseDot: {
    width: 6,
    height: 6,
    borderRadius: 3,
    backgroundColor: '#00FF44',
    marginRight: 6,
  },
  liveText: {
    color: '#FFFFFF',
    fontSize: 10,
    fontWeight: '700',
  },
  statsContainer: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    padding: 20,
    gap: 10,
  },
  statCard: {
    flex: 1,
    backgroundColor: '#141414',
    padding: 12,
    borderRadius: 12,
    borderWidth: 1,
    borderColor: '#262626',
  },
  statCardActive: {
    flex: 1,
    backgroundColor: '#052E16',
    padding: 12,
    borderRadius: 12,
    borderWidth: 1,
    borderColor: '#00FF44',
  },
  statCardAlert: {
    flex: 1,
    backgroundColor: '#451A03',
    padding: 12,
    borderRadius: 12,
    borderWidth: 1,
    borderColor: '#EF4444',
  },
  statNumber: {
    color: '#FFFFFF',
    fontSize: 24,
    fontWeight: '800',
    marginTop: 8,
  },
  statLabel: {
    color: '#A3A3A3',
    fontSize: 10,
    marginTop: 2,
  },
  sectionTitle: {
    color: '#FFFFFF',
    fontSize: 14,
    fontWeight: '700',
    textTransform: 'uppercase',
    letterSpacing: 1,
    marginBottom: 10,
  },
  floorNav: {
    gap: 8,
    paddingVertical: 4,
  },
  floorButton: {
    backgroundColor: '#141414',
    paddingHorizontal: 16,
    paddingVertical: 8,
    borderRadius: 8,
    borderWidth: 1,
    borderColor: '#262626',
  },
  floorButtonActive: {
    backgroundColor: '#00FF44',
    borderColor: '#00FF44',
  },
  floorButtonText: {
    color: '#A3A3A3',
    fontWeight: '600',
    fontSize: 13,
  },
  floorButtonTextActive: {
    color: '#0A0A0A',
    fontWeight: '700',
  },
  maskCard: {
    backgroundColor: '#141414',
    borderRadius: 14,
    padding: 16,
    marginBottom: 12,
    borderWidth: 1,
    borderColor: '#262626',
  },
  maskCardHeader: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
  },
  maskId: {
    color: '#00FF44',
    fontWeight: '700',
    fontSize: 15,
    marginLeft: 8,
  },
  statusBadge: {
    paddingHorizontal: 8,
    paddingVertical: 4,
    borderRadius: 6,
  },
  statusBadgeText: {
    fontSize: 10,
    fontWeight: '800',
  },
  badgeCritical: { backgroundColor: '#EF4444', color: '#FFF' },
  badgeTrapped: { backgroundColor: '#F59E0B', color: '#0A0A0A' },
  badgeMoving: { backgroundColor: '#3B82F6', color: '#FFF' },
  badgeSafe: { backgroundColor: '#262626', color: '#A3A3A3' },
  divider: {
    height: 1,
    backgroundColor: '#262626',
    verticalMargin: 12,
    marginVertical: 12,
  },
  telemetryGrid: {
    flexDirection: 'row',
    justifyContent: 'space-between',
  },
  telemetryItem: {
    flex: 1,
  },
  telemetryLabel: {
    color: '#737373',
    fontSize: 10,
    marginTop: 4,
    marginBottom: 2,
  },
  telemetryValue: {
    color: '#FFFFFF',
    fontSize: 14,
    fontWeight: '700',
  },
});
