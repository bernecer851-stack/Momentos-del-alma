import React, { useState, useEffect } from 'react';
import { View, Text, TouchableOpacity, StyleSheet, ScrollView } from 'react-native';
import { Audio } from 'expo-av';
import AsyncStorage from '@react-native-async-storage/async-storage';

export default function App() {

  const [step, setStep] = useState("inicio");
  const [sound, setSound] = useState(null);

  async function playSound() {
    try {
      const { sound } = await Audio.Sound.createAsync(
        { uri: 'https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3' }
      );
      setSound(sound);
      await sound.playAsync();
    } catch (e) {
      console.log("Error al reproducir sonido", e);
    }
  }

  async function guardarRespuesta(valor) {
    try {
      await AsyncStorage.setItem('ultima_respuesta', valor);
      alert("Respuesta guardada");
    } catch (e) {
      console.log(e);
    }
  }

  useEffect(() => {
    return sound
      ? () => {
          sound.unloadAsync();
        }
      : undefined;
  }, [sound]);

  return (
    <View style={styles.container}>

      {step === "inicio" && (
        <>
          <Text style={styles.title}>SELAH</Text>
          <Text style={styles.text}>
            Una pregunta puede abrir el corazón.
          </Text>
          <TouchableOpacity style={styles.btn} onPress={() => setStep("pregunta")}>
            <Text style={styles.btnText}>Comenzar</Text>
          </TouchableOpacity>
        </>
      )}

      {step === "pregunta" && (
        <>
          <Text style={styles.title}>
            ¿Tengo que ser perfecto para que Dios me escuche?
          </Text>
          <TouchableOpacity style={styles.btn} onPress={() => setStep("reflexion")}>
            <Text style={styles.btnText}>Continuar</Text>
          </TouchableOpacity>
        </>
      )}

      {step === "reflexion" && (
        <ScrollView>
          <Text style={styles.text}>
            A veces creemos que para acercarnos a Dios tenemos que estar bien.{"\n\n"}
            Sin errores. Sin dudas. Sin fallas.{"\n\n"}
            Como si primero tuviéramos que arreglarlo todo para entonces poder ser escuchados.{"\n\n"}
            Pero la vida no es así.{"\n\n"}
            Todos fallamos. Todos tenemos momentos de debilidad. Todos cargamos cosas que nos pesan.{"\n\n"}
            Y aun así…{"\n\n"}
            “Mi gracia es suficiente para ti.”{"\n\n"}
            No se trata de ser perfecto.{"\n\n"}
            Se trata de ser coherente.{"\n\n"}
            De que poco a poco, lo que llevas dentro se acerque a lo que vives por fuera.{"\n\n"}
            De ser más verdadero. Más honesto contigo mismo. Más cercano al amor.{"\n\n"}
            No es cambiar todo de golpe.{"\n\n"}
            Es, tal vez, ser un poco mejor que ayer.{"\n\n"}
            Y aun en ese proceso… seguir siendo escuchado.
          </Text>
          <TouchableOpacity style={styles.btn} onPress={() => setStep("himno")}>
            <Text style={styles.btnText}>Escuchar himno</Text>
          </TouchableOpacity>
        </ScrollView>
      )}

      {step === "himno" && (
        <>
          <Text style={styles.text}>
            Escucha… y permite que el amor hable en tu interior.
          </Text>
          <TouchableOpacity style={styles.btn} onPress={playSound}>
            <Text style={styles.btnText}>▶ Reproducir</Text>
          </TouchableOpacity>
          <TouchableOpacity style={styles.btn} onPress={() => setStep("final")}>
            <Text style={styles.btnText}>Continuar</Text>
          </TouchableOpacity>
        </>
      )}

      {step === "final" && (
        <>
          <Text style={styles.text}>¿Qué sentiste?</Text>
          <TouchableOpacity style={styles.btn} onPress={() => guardarRespuesta("paz")}>
            <Text style={styles.btnText}>Paz</Text>
          </TouchableOpacity>
          <TouchableOpacity style={styles.btn} onPress={() => guardarRespuesta("esperanza")}>
            <Text style={styles.btnText}>Esperanza</Text>
          </TouchableOpacity>
          <TouchableOpacity style={styles.btn} onPress={() => guardarRespuesta("llore")}>
            <Text style={styles.btnText}>Lloré</Text>
          </TouchableOpacity>
          <TouchableOpacity style={styles.btn} onPress={() => guardarRespuesta("gratitud")}>
            <Text style={styles.btnText}>Gratitud</Text>
          </TouchableOpacity>
          <TouchableOpacity style={styles.btn} onPress={() => setStep("inicio")}>
            <Text style={styles.btnText}>Volver al inicio</Text>
          </TouchableOpacity>
        </>
      )}

    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex:1,
    justifyContent:'center',
    alignItems:'center',
    backgroundColor:'#0a1a2f',
    padding:20
  },
  title: {
    fontSize:24,
    color:'#fff',
    textAlign:'center',
    marginBottom:20
  },
  text: {
    fontSize:16,
    color:'#ddd',
    textAlign:'center',
    marginBottom:20,
    lineHeight:24
  },
  btn: {
    backgroundColor:'#d4af37',
    padding:15,
    marginTop:10,
    borderRadius:10,
    width:220,
    alignItems:'center'
  },
  btnText: {
    color:'#000',
    fontWeight:'bold'
  }
});
