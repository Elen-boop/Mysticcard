# Mysticcard
Mystic Cards React Native game 
// App.js
import React, { useState } from 'react';
import { StyleSheet, Text, View, Button, FlatList, TouchableOpacity, Animated } from 'react-native';
import { Audio } from 'expo-av';

// --- Card deck + meanings ---
const cards = [
  { suit: '♥', value: 'A', name: 'Ace of Hearts', meaning: 'New love, emotional beginnings, passion' },
  { suit: '♦', value: '2', name: 'Two of Diamonds', meaning: 'Decisions in career, opportunities' },
  { suit: '♣', value: '3', name: 'Three of Clubs', meaning: 'Friendship, growth, creativity' },
  { suit: '♠', value: '4', name: 'Four of Spades', meaning: 'Challenges, protection, obstacles' },
  // ... place all 52 cards here with deep meanings
];

// --- Main App ---
export default function App() {
  const [selectedCard, setSelectedCard] = useState(null);
  const [flipAnim] = useState(new Animated.Value(0));
  const [sound, setSound] = useState(null);

  // --- Flip Animation ---
  const flipCard = () => {
    Animated.sequence([
      Animated.timing(flipAnim, { toValue: 1, duration: 500, useNativeDriver: true }),
      Animated.timing(flipAnim, { toValue: 0, duration: 500, useNativeDriver: true }),
    ]).start();
  };

  // --- Play mystical sound ---
  const playSound = async () => {
    const { sound } = await Audio.Sound.createAsync(
      require('./assets/mystic.mp3')
    );
    setSound(sound);
    await sound.playAsync();
  };

  // --- Select random card ---
  const drawCard = () => {
    const random = cards[Math.floor(Math.random() * cards.length)];
    setSelectedCard(random);
    flipCard();
    playSound();
  };

  return (
    <View style={styles.container}>
      <Text style={styles.title}>✨ Mystic Cards ✨</Text>
      <Button title="Draw a Card" onPress={drawCard} />
      {selectedCard && (
        <Animated.View style={[styles.card, { transform: [{ rotateY: flipAnim.interpolate({ inputRange: [0, 1], outputRange: ['0deg', '180deg'] }) }] }]}>
          <Text style={styles.cardText}>{selectedCard.name}</Text>
          <Text style={styles.meaning}>{selectedCard.meaning}</Text>
        </Animated.View>
      )}
      {/* Placeholder for AI interpretation / spreads */}
      <View style={styles.aiContainer}>
        <Text style={styles.aiTitle}>💫 AI Interpretation</Text>
        {selectedCard && (
          <Text style={styles.aiText}>AI suggests insight based on {selectedCard.name}</Text>
        )}
      </View>
      {/* Placeholder for User profile + history */}
      <View style={styles.history}>
        <Text>User Profile & History (will save drawn cards)</Text>
      </View>
    </View>
  );
}

// --- Styles ---
const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: '#111', alignItems: 'center', justifyContent: 'center', padding: 20 },
  title: { fontSize: 28, color: '#f0c', marginBottom: 20, fontWeight: 'bold' },
  card: { width: 250, height: 150, backgroundColor: '#222', marginTop: 20, alignItems: 'center', justifyContent: 'center', borderRadius: 10, padding: 10 },
  cardText: { color: '#fff', fontSize: 20, fontWeight: 'bold' },
  meaning: { color: '#ccc', marginTop: 10, textAlign: 'center' },
  aiContainer: { marginTop: 30, padding: 10, backgroundColor: '#333', borderRadius: 8 },
  aiTitle: { color: '#ff8', fontSize: 18, fontWeight: 'bold', marginBottom: 5 },
  aiText: { color: '#eee' },
  history: { marginTop: 30, padding: 10, backgroundColor: '#222', borderRadius: 8, width: '100%', alignItems: 'center' },
});