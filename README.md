import os 
import yt_dlp
from datetime import datetime

class Colores:
    VERDE = '\033[92m'
    AMARILLO = '\033[93m'
    AZUL = '\033[94m'
    MAGENTA = '\033[95m'
    CYAN = '\033[96m'
    ROJO = '\033[91m'
    NEGRITA = '\033[1m'
    RESET = '\033[0m'

class DescargadorPro:
    def __init__(self):
        self.carpeta = os.path.expanduser("~/Desktop/videos")  # <- Cambiado a tu carpeta
        self.crear_carpetas()
        self.mostrar_version()
    
    def mostrar_version(self):
        """Muestra la versión de yt-dlp (opcional)"""
        try:
            import subprocess
            version = subprocess.check_output(['yt-dlp', '--version'], text=True).strip()
            print(f"{Colores.VERDE}📦 yt-dlp versión: {version}{Colores.RESET}")
        except:
            pass
    
    def crear_carpetas(self):
        if not os.path.exists(self.carpeta):
            os.makedirs(self.carpeta)
    
    def obtener_calidades(self, url):
        """Obtiene calidades disponibles"""
        try:
            print(f"{Colores.CYAN}🔍 Analizando video...{Colores.RESET}")
            
            with yt_dlp.YoutubeDL({'quiet': True}) as ydl:
                info = ydl.extract_info(url, download=False)
                formatos = info.get('formats', [])
                
                calidades = []
                calidades_vistas = set()
                
                for f in formatos:
                    if f.get('height') and f.get('vcodec') != 'none':
                        h = f['height']
                        if h not in calidades_vistas:
                            calidades_vistas.add(h)
                            calidades.append({
                                'height': h,
                                'format_id': f['format_id'],
                                'ext': f.get('ext', 'mp4')
                            })
                
                calidades.sort(key=lambda x: x['height'], reverse=True)
                
                if calidades:
                    print(f"\n{Colores.CYAN}📊 CALIDADES DISPONIBLES:{Colores.RESET}")
                    print(f"{Colores.AMARILLO}─────────────────────{Colores.RESET}")
                    for i, q in enumerate(calidades, 1):
                        estrella = "⭐" if q['height'] >= 1080 else ""
                        print(f"{i}. {q['height']}p {estrella} [{q['ext']}]")
                
                return calidades
                
        except Exception as e:
            print(f"{Colores.ROJO}❌ Error: {e}{Colores.RESET}")
            return []
    
    def descargar(self, url, calidad):
        try:
            print(f"\n{Colores.VERDE}📥 Descargando en {calidad['height']}p...{Colores.RESET}")
            
            ydl_opts = {
                'outtmpl': f'{self.carpeta}/%(title)s.%(ext)s',
                'format': calidad['format_id'] + '+bestaudio/best',
                'merge_output_format': 'mp4',
            }
            
            with yt_dlp.YoutubeDL(ydl_opts) as ydl:
                info = ydl.extract_info(url, download=False)
                print(f"{Colores.AMARILLO}📹 Video: {info.get('title', 'N/A')[:50]}...{Colores.RESET}")
                
                inicio = datetime.now()
                ydl.download([url])
                fin = datetime.now()
                
                print(f"\n{Colores.VERDE}✅ ¡COMPLETADO!{Colores.RESET}")
                print(f"⏱️  {(fin-inicio).total_seconds():.1f}s")
                print(f"📁 {self.carpeta}")
                
        except Exception as e:
            print(f"{Colores.ROJO}❌ Error: {e}{Colores.RESET}")
    
    def menu(self):
        while True:
            print(f"\n{Colores.CYAN}{Colores.NEGRITA}╔════════════════════════════╗{Colores.RESET}")
            print(f"{Colores.CYAN}{Colores.NEGRITA}║     DOWNLOADER PRO        ║{Colores.RESET}")
            print(f"{Colores.CYAN}{Colores.NEGRITA}╚════════════════════════════╝{Colores.RESET}")
            print(f"{Colores.VERDE}📁 {self.carpeta}{Colores.RESET}")
            print(f"\n{Colores.AMARILLO}1. 🎬 Descargar video{Colores.RESET}")
            print(f"{Colores.AMARILLO}2. 🎵 Solo audio{Colores.RESET}")
            print(f"{Colores.AMARILLO}3. 📂 Cambiar carpeta{Colores.RESET}")
            print(f"{Colores.AMARILLO}4. ❌ Salir{Colores.RESET}")
            
            op = input(f"\n{Colores.VERDE}👉 Opción: {Colores.RESET}").strip()
            
            if op == "1":
                url = input("🌐 URL: ").strip()
                calidades = self.obtener_calidades(url)
                
                if calidades:
                    try:
                        elec = int(input(f"\n{Colores.CYAN}🎯 Elige (1-{len(calidades)}): {Colores.RESET}"))
                        if 1 <= elec <= len(calidades):
                            self.descargar(url, calidades[elec-1])
                    except:
                        print(f"{Colores.ROJO}❌ Número inválido{Colores.RESET}")
                
                input(f"\n{Colores.CYAN}⏎ Enter...{Colores.RESET}")
            
            elif op == "2":
                url = input("🌐 URL: ").strip()
                print(f"{Colores.MAGENTA}🎵 Descargando audio...{Colores.RESET}")
                
                ydl_opts = {
                    'outtmpl': f'{self.carpeta}/%(title)s.%(ext)s',
                    'format': 'bestaudio/best',
                    'postprocessors': [{
                        'key': 'FFmpegExtractAudio',
                        'preferredcodec': 'mp3',
                        'preferredquality': '192',
                    }],
                }
                with yt_dlp.YoutubeDL(ydl_opts) as ydl:
                    ydl.download([url])
                input(f"\n{Colores.CYAN}⏎ Enter...{Colores.RESET}")
            
            elif op == "3":
                nueva = input("📁 Nueva ruta: ").strip()
                if nueva:
                    self.carpeta = os.path.expanduser(nueva)
                    self.crear_carpetas()
                input(f"\n{Colores.CYAN}⏎ Enter...{Colores.RESET}")
            
            elif op == "4":
                print(f"{Colores.MAGENTA}👋 ¡Hasta luego!{Colores.RESET}")
                break

if __name__:="__main__":
    app = DescargadorPro()
    app.menu()
