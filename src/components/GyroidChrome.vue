<template>
  <canvas ref="canvasRef" class="gyroid-canvas"></canvas>
</template>

<script setup lang="ts">
import { onMounted, ref, onUnmounted } from 'vue';

const canvasRef = ref<HTMLCanvasElement | null>(null);

const vertexShaderSource = `#version 300 es
in vec2 position;
void main() {
  gl_Position = vec4(position, 0.0, 1.0);
}
`;

const fragmentShaderSource = `#version 300 es
precision highp float;

uniform vec2 u_resolution;
uniform vec2 u_mouse;

out vec4 outColor;

#define MAX_DIST 15.0

// --- PHASE 1: ROBUST GEOMETRY ---

// Hash function for randomness
vec3 hash33(vec3 p) {
    p = fract(p * vec3(443.897, 441.423, 437.195));
    p += dot(p, p.yxz + 19.19);
    return fract((p.xxy + p.yxx) * p.zyx);
}

// 3D Voronoi returning F1 and F2
vec2 voronoi(vec3 x) {
    vec3 p = floor(x);
    vec3 f = fract(x);
    
    float f1 = 8.0;
    float f2 = 8.0;
    
    for(int k = -1; k <= 1; k++) {
        for(int j = -1; j <= 1; j++) {
            for(int i = -1; i <= 1; i++) {
                vec3 b = vec3(float(i), float(j), float(k));
                vec3 r = vec3(b) - f + hash33(p + b);
                float d = dot(r, r);
                
                if(d < f1) {
                    f2 = f1;
                    f1 = d;
                } else if(d < f2) {
                    f2 = d;
                }
            }
        }
    }
    
    return vec2(sqrt(f1), sqrt(f2));
}

// --- LIQUID CHROME LIGHTING (Matching Reference) ---

vec3 getStudioEnv(vec3 r) {
    // High contrast gradient like reference
    float top = smoothstep(-0.5, 0.6, r.y);
    float bottom = smoothstep(0.2, -0.6, r.y);
    
    // Very high contrast: near black to bright white
    vec3 col = vec3(0.03);                                // Very dark base
    col = mix(col, vec3(1.5, 1.5, 1.55), top);            // Very bright top
    col = mix(col, vec3(0.02, 0.02, 0.03), bottom);       // Near black bottom
    
    // Sharp highlight streaks for liquid metal look
    float streak = pow(abs(sin(r.x * 2.5 + r.z * 1.5)), 15.0) * 0.4;
    col += vec3(streak);
    
    return col;
}

// Smooth Minimum - creates smooth blended connections
float smin(float a, float b, float k) {
    float h = max(k - abs(a - b), 0.0) / k;
    return min(a, b) - h * h * k * 0.25;
}

// STEP 5: Organic Grid with SMOOTH JUNCTIONS and VARIABLE THICKNESS
float map(vec3 p) {
    float spacing = 2.5;
    float smoothness = 0.4;
    
    // DOMAIN WARP: Bend the space to create organic curves
    vec3 original = p;
    float warpStr = 0.7;
    p += sin(original.yzx * 2.0 + 1.5) * warpStr;
    p += sin(original.zxy * 1.5 + 0.5) * (warpStr * 0.5);
    p += sin(original.xzy * 1.0 + 2.0) * (warpStr * 0.3);
    
    // VARIABLE THICKNESS: More volume
    float thicknessBase = 0.11;  // Thicker for more 3D volume
    float thicknessVar = 0.03;   // Slight variation
    float noise = sin(original.x * 1.5) * sin(original.y * 1.3) * sin(original.z * 1.7);
    float thickness = thicknessBase + thicknessVar * (noise * 0.5 + 0.5);
    
    // Repeat space to create infinite grid
    vec3 q = mod(p + spacing * 0.5, spacing) - spacing * 0.5;
    
    // Distance to nearest grid line
    float lineX = length(vec2(q.y, q.z));
    float lineY = length(vec2(q.x, q.z));
    float lineZ = length(vec2(q.x, q.y));
    
    // Combine with SMOOTH MIN for organic junctions
    float d = smin(lineX, lineY, smoothness);
    d = smin(d, lineZ, smoothness);
    
    return d - thickness;
}

vec3 getNormal(vec3 p) {
    vec2 e = vec2(0.001, 0.0);
    return normalize(vec3(
        map(p + e.xyy) - map(p - e.xyy),
        map(p + e.yxy) - map(p - e.yxy),
        map(p + e.yyx) - map(p - e.yyx)
    ));
}

void main() {
    vec2 uv = (gl_FragCoord.xy - 0.5 * u_resolution.xy) / u_resolution.y;

    // Mouse: Camera Orbit/Pan
    vec2 m = (u_mouse - 0.5) * 2.0; 
    
    // Camera: INSIDE THE ROOM (Closer Z)
    vec3 ro = vec3(0, 0, -2.5); 
    ro.xy += m * 1.5; 

    vec3 rd = normalize(vec3(uv, 1.4));

    // Raymarch: Solid Mode
    float t = 0.0;
    for(int i = 0; i < 150; i++) {
        vec3 pos = ro + rd * t;
        float d = map(pos);
        if(d < 0.001) break;
        t += d * 0.6; 
        if(t > MAX_DIST) break;
    }
    
    // Black Background
    if(t > MAX_DIST) {
        outColor = vec4(0.0, 0.0, 0.0, 1.0);
        return;
    }

    vec3 p = ro + rd * t;
    vec3 n = getNormal(p);
    vec3 r = reflect(rd, n);

    // --- LIQUID CHROME MATERIAL (Matching Reference) ---
    vec3 env = getStudioEnv(r);
    
    // Strong Fresnel for metallic edge reflections
    float fres = pow(1.0 - max(0.0, dot(n, -rd)), 4.0);
    
    // Sharp Specular for liquid metal shine
    vec3 L = normalize(vec3(0.3, 1.0, 0.2));
    vec3 H = normalize(L - rd);
    float spec = pow(max(0.0, dot(n, H)), 60.0);
    
    // Pure mirror chrome - no tint
    vec3 col = env * 1.0;                        // Pure environment reflection
    col += vec3(1.2) * spec * 1.0;               // Sharp white specular
    col += vec3(0.8, 0.85, 0.9) * fres * 0.5;    // Cool fresnel rim
    
    // High contrast tone mapping
    col = col / (0.4 + col); 
    col = pow(col, vec3(0.9));

    // --- DEPTH FOG (3D ROOM FEEL) ---
    // Fades distant geometry to black to create depth perception
    float fog = smoothstep(2.0, MAX_DIST * 0.8, t);
    col = mix(col, vec3(0.0), fog);

    // Gamma
    outColor = vec4(pow(col, vec3(0.4545)), 1.0);
}
`;

let gl: WebGL2RenderingContext | null = null;
let program: WebGLProgram | null = null;
let positionBuffer: WebGLBuffer | null = null;
let animationFrameId: number;

const mousePos = { x: 0.5, y: 0.5 };
const targetMouse = { x: 0.5, y: 0.5 };

const handleMouseMove = (e: MouseEvent) => {
  targetMouse.x = e.clientX / window.innerWidth;
  targetMouse.y = 1.0 - e.clientY / window.innerHeight;
};

const lerp = (start: number, end: number, factor: number) => {
  return start + (end - start) * factor;
};

const initGL = () => {
  if (!canvasRef.value) return;
  gl = canvasRef.value.getContext('webgl2');
  if (!gl) return;

  const vs = gl.createShader(gl.VERTEX_SHADER)!;
  gl.shaderSource(vs, vertexShaderSource);
  gl.compileShader(vs);

  const fs = gl.createShader(gl.FRAGMENT_SHADER)!;
  gl.shaderSource(fs, fragmentShaderSource);
  gl.compileShader(fs);

  program = gl.createProgram()!;
  gl.attachShader(program, vs);
  gl.attachShader(program, fs);
  gl.linkProgram(program);

  positionBuffer = gl.createBuffer();
  gl.bindBuffer(gl.ARRAY_BUFFER, positionBuffer);
  gl.bufferData(gl.ARRAY_BUFFER, new Float32Array([-1, -1, 1, -1, -1, 1, -1, 1, 1, -1, 1, 1]), gl.STATIC_DRAW);

  const positionLocation = gl.getAttribLocation(program, 'position');
  gl.enableVertexAttribArray(positionLocation);
  gl.vertexAttribPointer(positionLocation, 2, gl.FLOAT, false, 0, 0);

  render(0);
};

const render = (_time: number) => {
  if (!gl || !program || !canvasRef.value) return;

  mousePos.x = lerp(mousePos.x, targetMouse.x, 0.03); // Faster response
  mousePos.y = lerp(mousePos.y, targetMouse.y, 0.03);

  gl.viewport(0, 0, canvasRef.value.width, canvasRef.value.height);
  gl.useProgram(program);

  const uResolution = gl.getUniformLocation(program, 'u_resolution');
  gl.uniform2f(uResolution, canvasRef.value.width, canvasRef.value.height);

  const uMouse = gl.getUniformLocation(program, 'u_mouse');
  gl.uniform2f(uMouse, mousePos.x, mousePos.y);

  gl.drawArrays(gl.TRIANGLES, 0, 6);
  animationFrameId = requestAnimationFrame(render);
};

const resize = () => {
  if (canvasRef.value) {
    canvasRef.value.width = window.innerWidth;
    canvasRef.value.height = window.innerHeight;
  }
};

onMounted(() => {
  resize();
  initGL();
  window.addEventListener('resize', resize);
  window.addEventListener('mousemove', handleMouseMove);
});

onUnmounted(() => {
  window.removeEventListener('resize', resize);
  window.removeEventListener('mousemove', handleMouseMove);
  cancelAnimationFrame(animationFrameId);
});
</script>

<style scoped>
.gyroid-canvas {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  z-index: -1;
  background: #000;
}
</style>
