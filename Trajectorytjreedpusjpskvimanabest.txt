import java.util.ArrayList;

// ============================================================
// REFERENCE TAMIL HOUSE - KARTHIGAI DEEPAM
// WITH FLYING PUSHPAKA VIMANA (STATIONARY CIRCULAR SLABS &
// COLONNADE DECKS + ORBITING / ALIGNABLE QUAD-ROTOR ESCORT
// DRONES WITH ADJUSTABLE DRONE COUNT SLIDER [0..27], ALIGN
// DRONES BUTTON [3x3x3 MATRIX LED CUBE / RANK LINE], OVOID
// MANDALA & CHEVRON DOME, 24 UNDER-DECK BRONZE-FILIGREE PETALS,
// + INTERACTIVE 3D PARAMETRIC CURVE GENERATOR [HELIX, KNOTS &
// FAI WORLD BALLOON CHAMPIONSHIP TRAJECTORIES] WITH HEIGHT,
// WIDTH & LENGTH SLIDERS + FLIGHT-PLANE SCRIBBLE CANVAS)
// COMPLETE APDE / PROCESSING JAVA MODE (P3D) SKETCH
//
// Coordinate convention:
//   X = left (-) / right (+)
//   Y = vertical (ground = 0, upward is negative)
//   Z = back (-) / front (+)
// ============================================================

// ---------------- COLOURS -------------------------------

final int CREAM       = 0xFFF0E6D8;
final int CREAM_LIGHT = 0xFFFFF8EC;
final int CREAM_DARK  = 0xFFD7C6AE;

final int TEAL        = 0xFF263F49;
final int TEAL_LIGHT  = 0xFF3D6069;
final int TEAL_DARK   = 0xFF142C35;

final int ROOF        = 0xFF252B30;
final int ROOF_LIGHT  = 0xFF626B70;
final int GLASS       = 0xFF183B3C;
final int GLASS_GREEN = 0xFF5DAB7C;

final int BLACK       = 0xFF17191A;
final int GOLD        = 0xFFFFC34F;
final int GOLD_DARK   = 0xFF98611F;
final int GOLD_BRIGHT = 0xFFFFE28A;
final int BRONZE_GOLD = 0xFFC98A2C;
final int DEEP_GOLD   = 0xFFB07319;
final int DARK_BRONZE = 0xFF3B2B1C;
final int CROWN_METAL = 0xFF2E2A28;
final int IVORY_PEARL = 0xFFFFF4DC;
final int RED         = 0xFFB83229;
final int RED_LIGHT   = 0xFFE0523C;
final int GREEN       = 0xFF16834A;
final int GREEN_LIGHT = 0xFF43B86C;
final int BLUE        = 0xFF285A9B;
final int WHITE       = 0xFFFFFFFF;

final int TILE        = 0xFF985544;
final int ROAD        = 0xFF343638;
final int SOIL        = 0xFF615747;

final int LEAF        = 0xFF397347;
final int LEAF_DARK   = 0xFF204A31;
final int LEAF_LIGHT  = 0xFF66A054;

// ---------------- LAMP, TRACER, STAR & VORTEX CLASSES ---

class Lamp {
  float x, y, z;
  float phase;
  int zone;
  float size;

  Lamp(float px, float py, float pz, int pzone) {
    x = px;
    y = py;
    z = pz;
    zone = pzone;
    phase = random(TWO_PI);
    size = random(0.88, 1.12);
  }
}

class AirTracer {
  float x, y, z;
  float px, py, pz;
  float life;

  AirTracer() {
    respawn(true);
  }

  void respawn(boolean randomX) {
    x = randomX ? random(-480, 480) : random(-500, -320);
    y = random(-640, -25);
    z = random(-280, 380);
    px = x;
    py = y;
    pz = z;
    life = random(0.4, 1.0);
  }
}

class SkyStar {
  float x, y, z;
  float size;
  float phase;

  SkyStar(float sx, float sy, float sz) {
    x = sx;
    y = sy;
    z = sz;
    size = random(1.8, 3.8);
    phase = random(TWO_PI);
  }
}

class VimanaVortexParticle {
  float radius;
  float angle;
  float yBase;
  float speedFactor;
  float phase;

  VimanaVortexParticle() {
    radius = random(15.5, 29.5);
    angle = random(TWO_PI);
    yBase = random(-9.5, 4.5);
    speedFactor = random(0.65, 1.35);
    phase = random(TWO_PI);
  }
}

ArrayList<Lamp> lamps = new ArrayList<Lamp>();
ArrayList<AirTracer> tracers = new ArrayList<AirTracer>();
ArrayList<SkyStar> stars = new ArrayList<SkyStar>();
ArrayList<VimanaVortexParticle> vimanaVortex = new ArrayList<VimanaVortexParticle>();

// Flight-plane scribble path & 3D aerial trajectory buffers
// Note: flightPath stores (worldX, verticalOffsetY, worldZ)
ArrayList<PVector> rawScribblePoints = new ArrayList<PVector>();
ArrayList<PVector> flightPath        = new ArrayList<PVector>();
ArrayList<PVector> airTrail          = new ArrayList<PVector>();

// Reusable vectors to avoid per-frame GC allocation on APDE
PVector airVec = new PVector();
PVector dirVec = new PVector();
PVector side1  = new PVector();
PVector side2  = new PVector();
PVector upRef  = new PVector();

// Batched PShapes for high-FPS rendering on APDE
PShape vimanaBodyShape;
PShape vimanaDomeFiligreeShape;
PShape vimanaPetalsShape;
PShape vimanaPetalsFiligreeShape;
PShape lampBowlShape;
PShape gardenAndPalmsMeshShape;
PShape gardenAndPalmsLinesShape;

PFont uiFont;

// ---------------- CAMERA AND CONTROLS --------------------

float cameraYaw   = -0.08;
float cameraPitch =  0.10;
float cameraZoom  =  0.90;
float cameraPanY  =  0.0;

float targetYaw   = -0.08;
float targetPitch =  0.10;
float targetZoom  =  0.90;
float targetPanY  =  0.0;

float lampBrightness = 1.0;
float lampDensity    = 1.0;
float flameSpeed     = 0.15;
float airflowSpeed   = 1.0;

// House architectural dimension sliders
float towerRearZ     = -185.0; // Rear Z of left tower (-260 to -140)
float leftWallStartX = -480.0; // Left end X of front compound wall (-540 to -340)

// Pushpaka Vimana flight, escort drones & lotus petal parameters
float vimanaScale       = 10.6;    // 1 Vimana meter = 10.6 world units
float vimanaAltitude    = 625.0;   // Center altitude of 3D trajectory above ground (530 to 760)
int   droneCount        = 6;       // Number of quad-rotor escort drones (0 to 27 for 3x3x3 LED cube)
float droneSpeed        = 14.0;    // Orbit & rotor speed for escort drones (0 to 24)
float droneOrbitRadius  = 23.0;    // Orbit / formation distance of escort drones in meters (18 to 34)
float petalLowerAngle   = 0.22;    // Lower tilt angle of lotus petals in radians (0.0 to 0.82)
float petalSpread       = 1.12;    // Outward radial spread factor of lotus petals (0.80 to 1.60)
float dronePropAngle    = 0.0;
float droneOrbitAngle   = 0.0;
float vimanaFlightPhase = 0.0;
float vimanaX           = 235.0;
float vimanaY           = -625.0;
float vimanaZ           = 15.0;
float vimanaHeading     = -HALF_PI;
float vimanaBankRoll    = 0.0;
float vimanaPitchTilt   = 0.0;
boolean vimanaOrbitMode = true;    // true = flying along 3D trajectory, false = hover over roof

// 3D Parametric Curve & Real FAI Balloon Race Trajectory Controls
int activeCurveType = 0;
final String[] CURVE_NAMES = {
  "3D HELIX COIL",
  "TORUS KNOT (3,4)",
  "VIVIANI 3D LOOP",
  "LISSAJOUS 3D",
  "TREFOIL 3D KNOT",
  "FAI 3D SHAPE",
  "FAI ELBOW 180",
  "FAI HESITATION"
};
float curveWidth  = 225.0; // X-axis half-span / radius (80 to 340)
float curveLength = 165.0; // Z-axis half-span / radius (80 to 300)
float curveHeight = 110.0; // Y-axis vertical climb/dive span (0 to 180)

// Flight-plane scribble canvas & trajectory parameters (X-Z horizontal plane)
final float PLANE_MIN_X = -420.0;
final float PLANE_MAX_X =  420.0;
final float PLANE_MIN_Z = -320.0;
final float PLANE_MAX_Z =  360.0;
final float PATH_STEP   =   10.0;  // Uniform 3D arc-length sample spacing (world units)

float   flightArcCursor    = 0.0;  // 3D arc distance traveled along flightPath
float   vimanaFlightSpeed  = 3.8;  // World units per frame along 3D trajectory
int     flightDirSign      = 1;    // +1 forward, -1 reverse (for ping-pong mode)
boolean scribbleClosedLoop = true; // true = closed loop, false = back-and-forth ping-pong
boolean scribbleDrawing    = false;
boolean showScribblePad    = true;
boolean showTrajectory     = true;
boolean hasCustomScribble  = false;

// Drone alignment state (triggered by ALIGN DRONES button or 'A' key)
boolean dronesAligned   = false;   // true = all drones aligned in 3x3x3 LED cube / rank line
boolean droneLineMode   = false;   // false = 3x3x3 Matrix LED Cube (27 nodes), true = Single Rank Line
float   droneAlignBlend = 0.0;     // Smooth morph blend 0.0 (orbit) <-> 1.0 (aligned)

// Reusable arrays for 3x3x3 matrix LED cube drone coordinates & lattice indices
float[] dronePosX  = new float[27];
float[] dronePosY  = new float[27];
float[] dronePosZ  = new float[27];
int[]   droneGridX = new int[27];
int[]   droneGridY = new int[27];
int[]   droneGridZ = new int[27];

boolean[] zones = {true, true, true, true};
String[] zoneNames = {
  "ROOF", "BALCONY", "COMPOUND", "GROUND"
};

boolean nightMode    = true;
boolean showAirflow  = false;
boolean backsideView = false;
boolean vimanaView   = false;
boolean showHUD      = true;

int selectedSlider = -1;
float previousMouseX;
float previousMouseY;
int frameNumber = 0;

// ============================================================
// SETUP
// ============================================================

void setup() {
  fullScreen(P3D);
  frameRate(30);
  // Note: Do NOT call smooth(4) on APDE P3D — MSAA FBO fails on many Android GPUs.

  uiFont = createFont("SansSerif", 14, true);
  textFont(uiFont);

  lampBowlShape = buildLampBowlShape();
  createLamps();
  createAirTracers();
  createStars();
  rebuildGardenAndPalms();
  initPushpakaVimana();
  resetToDefaultFlightPath();
}

// ============================================================
// MAIN DRAW
// ============================================================

void draw() {
  updateVimanaMotion();

  // If Vimana View is active, smoothly track the flying Pushpaka Vimana
  if (vimanaView) {
    targetPanY = -(vimanaY + 45.0) * 0.68;
    targetZoom = 1.15;
  }

  // Smooth camera transitions
  cameraYaw   = lerp(cameraYaw, targetYaw, 0.14);
  cameraPitch = lerp(cameraPitch, targetPitch, 0.14);
  cameraZoom  = lerp(cameraZoom, targetZoom, 0.16);
  cameraPanY  = lerp(cameraPanY, targetPanY, 0.14);

  if (nightMode) {
    background(10, 22, 46);
  } else {
    background(125, 180, 225);
  }

  pushMatrix();

  translate(width * 0.50, height * 0.72 + cameraPanY, 0);
  float fit = min(width / 1100.0, height / 900.0);
  scale(fit * cameraZoom);

  rotateX(cameraPitch);
  rotateY(cameraYaw);

  // Draw glowing moon and stars behind everything without halo depth-striping
  if (nightMode) {
    noLights();
    hint(DISABLE_DEPTH_TEST);
    drawMoonAndStars();
    hint(ENABLE_DEPTH_TEST);
  }

  applySceneLights();

  drawGround();
  drawHouse();

  drawCompoundWalls();
  drawEntrancePillars();
  drawGates();

  // Batched garden shrubs, flowers & palm trees
  shape(gardenAndPalmsMeshShape);
  noLights();
  shape(gardenAndPalmsLinesShape);
  applySceneLights();

  drawLamps();

  // Render the 3D aerial flight trajectory & live wake trail in the air
  if (showTrajectory) {
    noLights();
    drawVimanaTrajectoryInAir();
    applySceneLights();
  }

  // Render the Pushpaka Vimana (stationary slabs + escort drones)
  drawPushpakaVimana();

  if (showAirflow) {
    noLights();
    drawAirflowField();
  }

  popMatrix();

  // 2D Overlay: Main HUD + Flight-Plane Scribble Canvas
  begin2DOverlay();
  if (showHUD) {
    drawHUD();
  } else {
    drawMiniHudToggle();
  }
  drawScribblePad();
  end2DOverlay();

  frameNumber++;
}

void applySceneLights() {
  if (nightMode) {
    ambientLight(135, 130, 125);
    directionalLight(165, 165, 175, -0.35, 0.70, -0.50);
    // Subtle cool moonlight fill from the backside (-Z)
    directionalLight(55, 72, 105, 0.25, 0.45, 0.85);
    // Warm golden radiance cast downward from the Pushpaka Vimana
    pointLight(255, 196, 92, vimanaX, vimanaY + 95, vimanaZ);
  } else {
    ambientLight(175, 170, 165);
    directionalLight(215, 210, 200, -0.40, 0.70, -0.50);
  }
}

void begin2DOverlay() {
  hint(DISABLE_DEPTH_TEST);
  noLights();
  pushMatrix();
  camera();
}

void end2DOverlay() {
  popMatrix();
  perspective();
  hint(ENABLE_DEPTH_TEST);
}

// ============================================================
// EXOTIC 3D PARAMETRIC CURVES & REAL FAI BALLOON RACE PATHS
// + FLIGHT-PLANE SCRIBBLE & 3D ARC-LENGTH TRAJECTORY ENGINE
// ============================================================

float curveWorldY(float yOffset) {
  // Clamp safely above the house roof (-372) so the Vimana never collides
  return min(-425.0, -vimanaAltitude + yOffset);
}

void cycleParametricCurve() {
  activeCurveType = (activeCurveType + 1) % CURVE_NAMES.length;
  hasCustomScribble = false;
  rawScribblePoints.clear();
  scribbleClosedLoop = true;
  flightDirSign = 1;
  rebuildActiveParametricCurve();
}

void resetToDefaultFlightPath() {
  rawScribblePoints.clear();
  airTrail.clear();
  hasCustomScribble = false;
  scribbleClosedLoop = true;
  flightDirSign = 1;
  rebuildActiveParametricCurve();
}

void rebuildActiveParametricCurve() {
  if (hasCustomScribble && rawScribblePoints.size() >= 2) {
    finalizeScribbledFlightPath();
    return;
  }

  ArrayList<PVector> raw3D = new ArrayList<PVector>();
  int samples = (activeCurveType == 0 || activeCurveType == 5) ? 240 : 200;

  for (int i = 0; i < samples; i++) {
    float u = i / (float)samples;
    raw3D.add(evaluateParametricCurvePoint(activeCurveType, u));
  }

  ArrayList<PVector> uniform = resampleUniformPath3D(raw3D, scribbleClosedLoop, PATH_STEP);
  if (uniform.size() >= 2) {
    flightPath = uniform;
    if (flightArcCursor >= flightPath.size() * PATH_STEP) {
      flightArcCursor = 0.0;
    }
    airTrail.clear();
  }
}

PVector evaluateParametricCurvePoint(int type, float u) {
  float t = u * TWO_PI;
  float W = curveWidth;
  float L = curveLength;
  float H = curveHeight;
  float cz = 15.0; // Center over courtyard & house

  float px = 0.0;
  float py = 0.0;
  float pz = cz;

  if (type == 0) {
    // 1. 3D HELIX COIL: Closed multi-turn 3D cylindrical/elliptical helix
    //    Width = X radius, Length = Z radius, Height = vertical helix climb
    int turns = 3;
    float theta = t * turns;
    float radialBreath = 0.84 + 0.16 * sin(t);
    px = cos(theta) * W * radialBreath;
    pz = sin(theta) * L * radialBreath + cz;
    py = -cos(t) * (H * 0.55);
  } else if (type == 1) {
    // 2. TORUS KNOT (3, 4): Exotic 3D knot wound around a torus
    float p = 3.0;
    float q = 4.0;
    float rMod = 1.0 + 0.38 * cos(q * t);
    px = (W * 0.72) * rMod * cos(p * t);
    pz = (L * 0.72) * rMod * sin(p * t) + cz;
    py = -(H * 0.58) * sin(q * t);
  } else if (type == 2) {
    // 3. VIVIANI'S 3D CURVE: Sphere-cylinder intersection saddle figure-8
    px = W * (cos(t) * cos(t) - 0.35);
    pz = L * (cos(t) * sin(t)) + cz;
    py = -(H * 0.62) * sin(t);
  } else if (type == 3) {
    // 4. LISSAJOUS 3D KNOT: Coprime harmonic frequencies (2 : 3 : 5)
    px = W * sin(2.0 * t);
    pz = L * sin(3.0 * t + QUARTER_PI) + cz;
    py = -(H * 0.56) * sin(5.0 * t);
  } else if (type == 4) {
    // 5. TREFOIL 3D KNOT: Classic exotic mathematical prime knot
    px = (W * 0.38) * (sin(t) + 2.0 * sin(2.0 * t));
    pz = (L * 0.38) * (cos(t) - 2.0 * cos(2.0 * t)) + cz;
    py = -(H * 0.58) * sin(3.0 * t);
  } else if (type == 5) {
    // 6. FAI 3D SHAPE TASK (26th FAI World Hot Air Balloon Championship):
    //    Multi-tier stacked virtual cylinders ("Wedding Cake") carved by
    //    climbing/descending through wind-shear altitude layers
    float tierWave = sin(3.0 * t);
    float rScale = 0.52 + 0.32 * (0.5 + 0.5 * cos(t)) + 0.16 * cos(3.0 * t);
    px = cos(3.0 * t) * W * rScale;
    pz = sin(3.0 * t) * L * rScale + cz;
    // Smoothly stepped 3-layer altitude profile
    float altLayer = cos(t) + 0.28 * sin(3.0 * t) + 0.06 * tierWave;
    py = -(H * 0.52) * constrain(altLayer, -1.15, 1.15);
  } else if (type == 6) {
    // 7. FAI ELBOW / ANGLE TASK (Real Balloon World Championship Task):
    //    Pilots ride a low wind vector to a marker drop, then burn to climb
    //    into an opposing upper wind-shear stream for a sharp 180-deg V-turn
    float along = sin(t); // Outbound leg -> apex -> opposing return leg
    float shearOffset = sin(2.0 * t) * 0.24;
    px = W * along;
    pz = L * (0.55 * cos(t) + shearOffset) + cz;
    // Rapid climb at the apex into the opposing upper wind layer
    float climbEnvelope = tanhApprox(sin(t) * 2.4);
    py = -(H * 0.58) * climbEnvelope;
  } else {
    // 8. FAI HESITATION WALTZ & GORDON BENNETT MEMORIAL SLALOM:
    //    Altitude-bobbing across wind shear to curve around an excluded
    //    Marker Measurement Area (MMA) boundary between multiple targets
    px = W * sin(t);
    pz = L * (0.68 * sin(2.0 * t) + 0.32 * cos(t)) + cz;
    py = -(H * 0.56) * cos(2.0 * t);
  }

  return new PVector(px, py, pz);
}

float tanhApprox(float x) {
  float e2x = exp(constrain(2.0 * x, -12.0, 12.0));
  return (e2x - 1.0) / (e2x + 1.0);
}

void finalizeScribbledFlightPath() {
  if (rawScribblePoints.size() < 2) {
    rawScribblePoints.clear();
    return;
  }

  // Apply 3D vertical helix modulation onto the user's scribbled X-Z path
  ArrayList<PVector> lifted = new ArrayList<PVector>();
  int rawN = rawScribblePoints.size();
  for (int i = 0; i < rawN; i++) {
    PVector p = rawScribblePoints.get(i);
    float phase = (i / (float)max(1, rawN - 1)) * TWO_PI * 2.0;
    float yOff = -sin(phase) * (curveHeight * 0.50);
    lifted.add(new PVector(p.x, yOff, p.z));
  }

  ArrayList<PVector> smoothed = smoothPolyline3D(lifted, scribbleClosedLoop, 2);
  ArrayList<PVector> uniform = resampleUniformPath3D(smoothed, scribbleClosedLoop, PATH_STEP);
  if (uniform.size() >= 2) {
    flightPath = uniform;
    hasCustomScribble = true;
    flightDirSign = 1;

    int bestIdx = 0;
    float bestDistSq = 1e12;
    for (int i = 0; i < flightPath.size(); i++) {
      PVector pt = flightPath.get(i);
      float dx = pt.x - vimanaX;
      float dz = pt.z - vimanaZ;
      float d2 = dx * dx + dz * dz;
      if (d2 < bestDistSq) {
        bestDistSq = d2;
        bestIdx = i;
      }
    }
    flightArcCursor = bestIdx * PATH_STEP;
    airTrail.clear();
  }
}

ArrayList<PVector> smoothPolyline3D(ArrayList<PVector> src, boolean closed, int passes) {
  ArrayList<PVector> cur = new ArrayList<PVector>(src);
  for (int pass = 0; pass < passes; pass++) {
    int n = cur.size();
    if (n < 3) break;
    ArrayList<PVector> next = new ArrayList<PVector>();
    if (!closed) {
      next.add(cur.get(0).copy());
    }
    int limit = closed ? n : (n - 1);
    for (int i = 0; i < limit; i++) {
      PVector a = cur.get(i);
      PVector b = cur.get((i + 1) % n);
      next.add(new PVector(lerp(a.x, b.x, 0.25), lerp(a.y, b.y, 0.25), lerp(a.z, b.z, 0.25)));
      next.add(new PVector(lerp(a.x, b.x, 0.75), lerp(a.y, b.y, 0.75), lerp(a.z, b.z, 0.75)));
    }
    if (!closed) {
      next.add(cur.get(n - 1).copy());
    }
    cur = next;
  }
  return cur;
}

ArrayList<PVector> resampleUniformPath3D(ArrayList<PVector> pts, boolean closed, float step) {
  ArrayList<PVector> res = new ArrayList<PVector>();
  int n = pts.size();
  if (n < 2) return res;

  ArrayList<PVector> poly = new ArrayList<PVector>(pts);
  if (closed) {
    PVector first = pts.get(0);
    PVector last  = pts.get(n - 1);
    if (dist(first.x, first.y, first.z, last.x, last.y, last.z) > 1.0) {
      poly.add(first.copy());
    }
  }

  float totalLen = 0.0;
  for (int i = 0; i < poly.size() - 1; i++) {
    PVector a = poly.get(i);
    PVector b = poly.get(i + 1);
    totalLen += dist(a.x, a.y, a.z, b.x, b.y, b.z);
  }
  if (totalLen < step * 2.0) return poly;

  int count = max(12, floor(totalLen / step));
  float actualStep = totalLen / count;

  res.add(poly.get(0).copy());
  float targetDist = actualStep;
  float accum = 0.0;
  int seg = 0;

  while (seg < poly.size() - 1 && res.size() < count) {
    PVector a = poly.get(seg);
    PVector b = poly.get(seg + 1);
    float segLen = dist(a.x, a.y, a.z, b.x, b.y, b.z);
    if (segLen < 1e-4) {
      seg++;
      continue;
    }
    if (accum + segLen >= targetDist) {
      float t = (targetDist - accum) / segLen;
      res.add(new PVector(lerp(a.x, b.x, t), lerp(a.y, b.y, t), lerp(a.z, b.z, t)));
      targetDist += actualStep;
    } else {
      accum += segLen;
      seg++;
    }
  }

  if (!closed) {
    res.add(poly.get(poly.size() - 1).copy());
  }
  return res;
}

// Render the 3D parametric trajectory in the sky + ground projection + live wake trail
void drawVimanaTrajectoryInAir() {
  float basePlaneY = -vimanaAltitude;

  if (scribbleDrawing && rawScribblePoints.size() >= 2) {
    stroke(120, 245, 255, 230);
    strokeWeight(3.0);
    noFill();
    beginShape();
    for (int i = 0; i < rawScribblePoints.size(); i++) {
      PVector p = rawScribblePoints.get(i);
      vertex(p.x, basePlaneY, p.z);
    }
    endShape();
  }

  int n = flightPath.size();
  if (n >= 2) {
    // Outer golden 3D trajectory ribbon
    stroke(255, 198, 78, 130);
    strokeWeight(4.4);
    noFill();
    beginShape();
    for (int i = 0; i < n; i++) {
      PVector p = flightPath.get(i);
      vertex(p.x, curveWorldY(p.y), p.z);
    }
    if (scribbleClosedLoop) {
      PVector p0 = flightPath.get(0);
      vertex(p0.x, curveWorldY(p0.y), p0.z);
    }
    endShape();

    // Inner bright 3D centerline
    stroke(255, 248, 200, 238);
    strokeWeight(1.7);
    beginShape();
    for (int i = 0; i < n; i++) {
      PVector p = flightPath.get(i);
      vertex(p.x, curveWorldY(p.y), p.z);
    }
    if (scribbleClosedLoop) {
      PVector p0 = flightPath.get(0);
      vertex(p0.x, curveWorldY(p0.y), p0.z);
    }
    endShape();

    // Ground shadow footprint projection
    stroke(255, 210, 120, 48);
    strokeWeight(1.4);
    beginShape();
    for (int i = 0; i < n; i += 2) {
      PVector p = flightPath.get(i);
      vertex(p.x, -2.0, p.z);
    }
    if (scribbleClosedLoop) {
      PVector p0 = flightPath.get(0);
      vertex(p0.x, -2.0, p0.z);
    }
    endShape();

    // 3D directional chevrons + vertical altitude guide lines
    int stepTick = max(4, n / 20);
    for (int i = 0; i < n; i += stepTick) {
      PVector p  = flightPath.get(i);
      PVector pn = flightPath.get((i + 1) % n);
      float py0 = curveWorldY(p.y);
      float py1 = curveWorldY(pn.y);
      float dx = pn.x - p.x;
      float dz = pn.z - p.z;
      float len = sqrt(dx * dx + dz * dz);
      if (len > 0.01) {
        dx /= len;
        dz /= len;
        float sx = -dz;
        float sz =  dx;

        stroke(135, 245, 255, 215);
        strokeWeight(2.0);
        float tipX  = p.x + dx * 7.5;
        float tipZ  = p.z + dz * 7.5;
        float backX = p.x - dx * 5.5;
        float backZ = p.z - dz * 5.5;
        line(tipX, py1, tipZ, backX + sx * 4.5, py0, backZ + sz * 4.5);
        line(tipX, py1, tipZ, backX - sx * 4.5, py0, backZ - sz * 4.5);
      }

      stroke(140, 225, 255, 36);
      strokeWeight(1.0);
      line(p.x, py0, p.z, p.x, -2.0, p.z);
    }

    // Start / Gate marker sphere in 3D space
    PVector startPt = flightPath.get(0);
    pushMatrix();
    translate(startPt.x, curveWorldY(startPt.y), startPt.z);
    noStroke();
    fill(120, 250, 220, 225);
    sphereDetail(6);
    sphere(5.0);
    popMatrix();
  }

  // Live glowing wake trail behind the Vimana
  int tCount = airTrail.size();
  if (tCount >= 2) {
    for (int i = 0; i < tCount - 1; i++) {
      float frac = i / (float)(tCount - 1);
      PVector a = airTrail.get(i);
      PVector b = airTrail.get(i + 1);
      stroke(130, 245, 255, frac * 225);
      strokeWeight(1.2 + frac * 3.2);
      line(a.x, a.y, a.z, b.x, b.y, b.z);
    }
  }

  // Vertical plumb line directly beneath the Vimana
  stroke(255, 224, 130, 65);
  strokeWeight(1.2);
  line(vimanaX, vimanaY + 120, vimanaZ, vimanaX, -2.0, vimanaZ);
  noStroke();
}

// ============================================================
// BASIC 3D & BATCHED MESH HELPERS
// ============================================================

void boxAt(
  float x, float y, float z,
  float w, float h, float d,
  int c
) {
  pushMatrix();
  translate(x, y, z);
  noStroke();
  fill(c);
  box(w, h, d);
  popMatrix();
}

void drawWallSegment(
  float x1, float z1,
  float x2, float z2,
  float yBot, float yTop,
  float thick, int c
) {
  float dx = x2 - x1;
  float dz = z2 - z1;
  float len = sqrt(dx * dx + dz * dz);
  float theta = -atan2(dz, dx);

  pushMatrix();
  translate((x1 + x2) * 0.5, (yBot + yTop) * 0.5, (z1 + z2) * 0.5);
  rotateY(theta);
  noStroke();
  fill(c);
  box(len, abs(yBot - yTop), thick);
  popMatrix();
}

void addLitTri(
  PShape s,
  float x0, float y0, float z0, int c0,
  float x1, float y1, float z1, int c1,
  float x2, float y2, float z2, int c2
) {
  float ux = x1 - x0, uy = y1 - y0, uz = z1 - z0;
  float vx = x2 - x0, vy = y2 - y0, vz = z2 - z0;
  float nx = uy * vz - uz * vy;
  float ny = uz * vx - ux * vz;
  float nz = ux * vy - uy * vx;
  float len = sqrt(nx * nx + ny * ny + nz * nz);
  if (len > 1e-6) {
    nx /= len;
    ny /= len;
    nz /= len;
  } else {
    nx = 0; ny = -1; nz = 0;
  }

  s.normal(nx, ny, nz);
  s.fill(c0);
  s.vertex(x0, y0, z0);
  s.fill(c1);
  s.vertex(x1, y1, z1);
  s.fill(c2);
  s.vertex(x2, y2, z2);
}

void addBoxToShape(
  PShape s,
  float cx, float cy, float cz,
  float w, float h, float d,
  int c
) {
  float hx = w * 0.5;
  float hy = h * 0.5;
  float hz = d * 0.5;

  float x0 = cx - hx, x1 = cx + hx;
  float y0 = cy - hy, y1 = cy + hy;
  float z0 = cz - hz, z1 = cz + hz;

  // +Z
  addLitTri(s, x0, y0, z1, c, x1, y0, z1, c, x1, y1, z1, c);
  addLitTri(s, x0, y0, z1, c, x1, y1, z1, c, x0, y1, z1, c);
  // -Z
  addLitTri(s, x1, y0, z0, c, x0, y0, z0, c, x0, y1, z0, c);
  addLitTri(s, x1, y0, z0, c, x0, y1, z0, c, x1, y1, z0, c);
  // +X
  addLitTri(s, x1, y0, z1, c, x1, y0, z0, c, x1, y1, z0, c);
  addLitTri(s, x1, y0, z1, c, x1, y1, z0, c, x1, y1, z1, c);
  // -X
  addLitTri(s, x0, y0, z0, c, x0, y0, z1, c, x0, y1, z1, c);
  addLitTri(s, x0, y0, z0, c, x0, y1, z1, c, x0, y1, z0, c);
  // +Y
  addLitTri(s, x0, y1, z0, c, x1, y1, z0, c, x1, y1, z1, c);
  addLitTri(s, x0, y1, z0, c, x1, y1, z1, c, x0, y1, z1, c);
  // -Y
  addLitTri(s, x0, y0, z1, c, x1, y0, z1, c, x1, y0, z0, c);
  addLitTri(s, x0, y0, z1, c, x1, y0, z0, c, x0, y0, z0, c);
}

void addRotatedBoxToShape(
  PShape s,
  float cx, float cy, float cz,
  float rotY,
  float w, float h, float d,
  int c
) {
  float hx = w * 0.5;
  float hy = h * 0.5;
  float hz = d * 0.5;
  float ca = cos(rotY);
  float sa = sin(rotY);

  float[] lx = {-hx,  hx,  hx, -hx, -hx,  hx,  hx, -hx};
  float[] ly = {-hy, -hy,  hy,  hy, -hy, -hy,  hy,  hy};
  float[] lz = { hz,  hz,  hz,  hz, -hz, -hz, -hz, -hz};

  float[] wx = new float[8];
  float[] wy = new float[8];
  float[] wz = new float[8];

  for (int i = 0; i < 8; i++) {
    wx[i] = cx + lx[i] * ca + lz[i] * sa;
    wy[i] = cy + ly[i];
    wz[i] = cz - lx[i] * sa + lz[i] * ca;
  }

  int[][] faces = {
    {0, 1, 2, 3},
    {5, 4, 7, 6},
    {1, 5, 6, 2},
    {4, 0, 3, 7},
    {7, 6, 2, 3},
    {0, 1, 5, 4}
  };

  for (int f = 0; f < 6; f++) {
    int i0 = faces[f][0], i1 = faces[f][1], i2 = faces[f][2], i3 = faces[f][3];
    addLitTri(s, wx[i0], wy[i0], wz[i0], c, wx[i1], wy[i1], wz[i1], c, wx[i2], wy[i2], wz[i2], c);
    addLitTri(s, wx[i0], wy[i0], wz[i0], c, wx[i2], wy[i2], wz[i2], c, wx[i3], wy[i3], wz[i3], c);
  }
}

void addTorusRingToShape(PShape s, float majorR, float minorR, float yPos, int segs, int col) {
  for (int i = 0; i < segs; i++) {
    float a0 = (i / (float)segs) * TWO_PI;
    float a1 = ((i + 1) / (float)segs) * TWO_PI;
    float mid = (a0 + a1) * 0.5;
    float mx = cos(mid) * majorR;
    float mz = sin(mid) * majorR;
    float segLen = 2.0 * majorR * sin(PI / segs) + minorR * 0.5;
    addRotatedBoxToShape(s, mx, yPos, mz, -mid + HALF_PI, segLen, minorR * 2.0, minorR * 2.0, col);
  }
}

void addFrustumToShape(
  PShape s,
  float cx, float cy, float cz,
  float rBot, float rTop, float h,
  int segs, int col
) {
  float y0 = cy - h * 0.5;
  float y1 = cy + h * 0.5;
  for (int i = 0; i < segs; i++) {
    float a0 = (i / (float)segs) * TWO_PI;
    float a1 = ((i + 1) / (float)segs) * TWO_PI;
    float c0 = cos(a0), s0 = sin(a0);
    float c1 = cos(a1), s1 = sin(a1);

    float bx0 = cx + c0 * rBot, bz0 = cz + s0 * rBot;
    float bx1 = cx + c1 * rBot, bz1 = cz + s1 * rBot;
    float tx0 = cx + c0 * rTop, tz0 = cz + s0 * rTop;
    float tx1 = cx + c1 * rTop, tz1 = cz + s1 * rTop;

    addLitTri(s, tx0, y1, tz0, col, bx0, y0, bz0, col, bx1, y0, bz1, col);
    addLitTri(s, tx0, y1, tz0, col, bx1, y0, bz1, col, tx1, y1, tz1, col);
  }
}

void addCylinderToShape(PShape s, float cx, float cy, float cz, float r, float h, int segs, int col) {
  addFrustumToShape(s, cx, cy, cz, r, r, h, segs, col);
}

void addSphereToShape(PShape s, float cx, float cy, float cz, float r, int uSegs, int vSegs, int col) {
  for (int iv = 0; iv < vSegs; iv++) {
    float p0 = -HALF_PI + (iv / (float)vSegs) * PI;
    float p1 = -HALF_PI + ((iv + 1) / (float)vSegs) * PI;
    float y0 = cy + sin(p0) * r;
    float y1 = cy + sin(p1) * r;
    float r0 = cos(p0) * r;
    float r1 = cos(p1) * r;

    for (int iu = 0; iu < uSegs; iu++) {
      float t0 = (iu / (float)uSegs) * TWO_PI;
      float t1 = ((iu + 1) / (float)uSegs) * TWO_PI;

      float x00 = cx + cos(t0) * r0, z00 = cz + sin(t0) * r0;
      float x10 = cx + cos(t1) * r0, z10 = cz + sin(t1) * r0;
      float x01 = cx + cos(t0) * r1, z01 = cz + sin(t0) * r1;
      float x11 = cx + cos(t1) * r1, z11 = cz + sin(t1) * r1;

      addLitTri(s, x00, y0, z00, col, x10, y0, z10, col, x11, y1, z11, col);
      addLitTri(s, x00, y0, z00, col, x11, y1, z11, col, x01, y1, z01, col);
    }
  }
}

// ============================================================
// PUSHPAKA VIMANA:
// - BATCHED STATIC SUPERSTRUCTURE PSHAPE (HIGH FPS ON APDE)
// - DYNAMICALLY ADJUSTABLE 24 UNDER-DECK FILIGREE PETALS
// - QUAD-ROTOR PUSHPAKA ESCORT DRONES ORBIT OR ALIGN INTO A
//   SYNCHRONIZED 3x3x3 MATRIX LED CUBE / RANK LINE VIA BUTTON
// ============================================================

void initPushpakaVimana() {
  vimanaVortex.clear();
  for (int i = 0; i < 48; i++) {
    vimanaVortex.add(new VimanaVortexParticle());
  }

  vimanaBodyShape         = buildFullVimanaBodyShape();
  vimanaDomeFiligreeShape = buildKalashaDomeFiligreeShape();
  rebuildVimanaPetals();
}

PShape buildFullVimanaBodyShape() {
  PShape s = createShape();
  s.beginShape(TRIANGLES);
  s.noStroke();

  // 1. Big Golden Stage (y = 0.18m .. -1.75m)
  appendBigGoldenStage(s);
  addTorusRingToShape(s, 13.85, 0.16, -0.78, 42, GOLD_BRIGHT);
  addTorusRingToShape(s, 12.68, 0.14,  0.22, 42, GOLD_BRIGHT);
  addTorusRingToShape(s, 12.35, 0.08,  0.85, 42, GOLD);
  for (int i = 0; i < 48; i++) {
    float ang = (i / 48.0) * TWO_PI;
    addBoxToShape(s, cos(ang) * 12.35, 0.52, sin(ang) * 12.35, 0.11, 0.64, 0.11, BRONZE_GOLD);
  }
  for (int i = 0; i < 16; i++) {
    float ang = (i / 16.0) * TWO_PI;
    addRotatedBoxToShape(s, sin(ang) * 8.95, -1.55, cos(ang) * 8.95, ang, 0.34, 0.42, 8.2, DEEP_GOLD);
    addRotatedBoxToShape(s, sin(ang) * 9.20, -1.78, cos(ang) * 9.20, ang, 0.24, 0.18, 7.6, GOLD_BRIGHT);
  }

  // 2. First Colonnade Deck & Wide Circular Stage
  appendAnnularDeck(s, 4.20, 9.65, -4.60, 0.56);
  appendFirstDeckRoundStage(s);

  addTorusRingToShape(s, 9.55,  0.06, -4.58, 38, BRONZE_GOLD);
  addTorusRingToShape(s, 10.95, 0.06, -4.58, 42, GOLD_BRIGHT);
  addTorusRingToShape(s, 12.20, 0.07, -4.58, 42, BRONZE_GOLD);
  addTorusRingToShape(s, 12.78, 0.14, -4.84, 42, GOLD_BRIGHT);

  addTorusRingToShape(s, 12.45, 0.09, -4.54, 42, BRONZE_GOLD);
  addTorusRingToShape(s, 12.45, 0.07, -4.14, 42, GOLD);
  addTorusRingToShape(s, 12.45, 0.10, -3.72, 42, GOLD_BRIGHT);
  for (int i = 0; i < 48; i++) {
    float ang = (i / 48.0) * TWO_PI;
    float bx = cos(ang) * 12.45;
    float bz = sin(ang) * 12.45;
    if (i % 3 == 0) {
      addBoxToShape(s, bx, -4.13, bz, 0.17, 0.84, 0.17, GOLD);
      addBoxToShape(s, bx, -3.60, bz, 0.13, 0.14, 0.13, GOLD_BRIGHT);
    } else {
      addBoxToShape(s, bx, -4.13, bz, 0.09, 0.80, 0.09, BRONZE_GOLD);
    }
  }

  for (int i = 0; i < 16; i++) {
    float ang = (i / 16.0) * TWO_PI;
    addRotatedBoxToShape(s, sin(ang) * 10.35, -5.26, cos(ang) * 10.35, ang, 0.30, 0.32, 3.8, DEEP_GOLD);
    addRotatedBoxToShape(s, sin(ang) * 10.45, -5.44, cos(ang) * 10.45, ang, 0.20, 0.14, 3.4, GOLD_BRIGHT);
  }
  for (int i = 0; i < 12; i++) {
    float ang = (i / 12.0) * TWO_PI;
    addRotatedBoxToShape(s, sin(ang) * 6.95, -5.08, cos(ang) * 6.95, ang, 0.28, 0.28, 5.2, DEEP_GOLD);
  }

  addTorusRingToShape(s, 4.26, 0.08, -3.56, 28, GOLD_BRIGHT);
  addTorusRingToShape(s, 4.26, 0.09, -4.52, 28, BRONZE_GOLD);
  for (int i = 0; i < 24; i++) {
    float ang = (i / 24.0) * TWO_PI;
    addBoxToShape(s, cos(ang) * 4.26, -4.04, sin(ang) * 4.26, 0.11, 0.96, 0.11, GOLD);
  }

  for (int i = 0; i < 12; i++) {
    float ang = (i / 12.0) * TWO_PI;
    float px = cos(ang) * 8.9;
    float pz = sin(ang) * 8.9;

    addCylinderToShape(s, px, -3.10, pz, 0.32, 3.05, 10, BRONZE_GOLD);
    addBoxToShape(s, px, -4.40, pz, 0.84, 0.36, 0.84, GOLD);
    addBoxToShape(s, px, -1.72, pz, 0.90, 0.36, 0.90, GOLD_BRIGHT);

    float midAng = ang + PI / 12.0;
    float spanLen = 2.0 * 8.9 * sin(PI / 12.0);
    addRotatedBoxToShape(s, cos(midAng) * 8.9, -1.78, sin(midAng) * 8.9, -midAng + HALF_PI, spanLen, 0.38, 0.40, GOLD);
  }

  // 3. Lower Colonnade Deck (Deck 2)
  appendAnnularDeck(s, 4.20, 9.25, -9.20, 0.62);

  for (int i = 0; i < 12; i++) {
    float ang = (i / 12.0) * TWO_PI;
    addRotatedBoxToShape(s, sin(ang) * 6.72, -9.72, cos(ang) * 6.72, ang, 0.30, 0.32, 4.9, DEEP_GOLD);
  }

  addTorusRingToShape(s, 4.26, 0.08, -8.16, 28, GOLD_BRIGHT);
  addTorusRingToShape(s, 4.26, 0.09, -9.12, 28, BRONZE_GOLD);
  for (int i = 0; i < 24; i++) {
    float ang = (i / 24.0) * TWO_PI;
    addBoxToShape(s, cos(ang) * 4.26, -8.64, sin(ang) * 4.26, 0.11, 0.96, 0.11, GOLD);
  }

  for (int i = 0; i < 12; i++) {
    float ang = (i / 12.0) * TWO_PI;
    float px = cos(ang) * 8.6;
    float pz = sin(ang) * 8.6;

    addCylinderToShape(s, px, -7.18, pz, 0.32, 4.05, 10, BRONZE_GOLD);
    addBoxToShape(s, px, -9.00, pz, 0.84, 0.38, 0.84, GOLD);
    addBoxToShape(s, px, -5.32, pz, 0.90, 0.38, 0.90, GOLD_BRIGHT);

    float midAng = ang + PI / 12.0;
    float spanLen = 2.0 * 8.6 * sin(PI / 12.0);
    addRotatedBoxToShape(s, cos(midAng) * 8.6, -5.38, sin(midAng) * 8.6, -midAng + HALF_PI, spanLen, 0.40, 0.42, GOLD);
  }

  addTorusRingToShape(s, 9.02, 0.08, -8.28, 36, GOLD);
  for (int i = 0; i < 36; i++) {
    float ang = (i / 36.0) * TWO_PI;
    addBoxToShape(s, cos(ang) * 9.02, -8.74, sin(ang) * 9.02, 0.09, 0.90, 0.09, BRONZE_GOLD);
  }

  // Central Structural Core Shaft
  addCylinderToShape(s, 0, -5.48, 0, 1.18, 11.75, 16, BRONZE_GOLD);
  addTorusRingToShape(s, 1.36, 0.16, -9.00, 20, GOLD_BRIGHT);
  addTorusRingToShape(s, 1.36, 0.16, -4.60, 20, GOLD_BRIGHT);
  addTorusRingToShape(s, 1.36, 0.16, -0.35, 20, GOLD_BRIGHT);

  // 4. Illuminated Sanctum Arcade, Ovoid Mandala & Chevron Dome + Crown
  addCylinderToShape(s, 0, 1.25, 0, 6.75, 1.95, 24, 0xFFFFDF8A);
  addTorusRingToShape(s, 7.45, 0.16, 2.25, 36, DARK_BRONZE);
  for (int i = 0; i < 16; i++) {
    float ang = (i / 16.0) * TWO_PI;
    float px = cos(ang) * 7.38;
    float pz = sin(ang) * 7.38;
    addCylinderToShape(s, px, 1.22, pz, 0.20, 1.90, 8, BRONZE_GOLD);
    addBoxToShape(s, px, 2.02, pz, 0.62, 0.28, 0.62, GOLD_BRIGHT);
  }

  appendKalashaDome(s);
  addTorusRingToShape(s, 7.48, 0.16,  4.85, 36, DARK_BRONZE);
  addTorusRingToShape(s, 8.46, 0.15,  8.45, 36, GOLD_BRIGHT);
  addTorusRingToShape(s, 7.62, 0.18, 12.15, 36, DARK_BRONZE);

  // Dark Bronze-Charcoal Crown Leaves & Finial Spire
  for (int i = 0; i < 8; i++) {
    float ang = (i / 8.0) * TWO_PI;
    appendCrownLeaf(s, cos(ang) * 3.85, 15.45, sin(ang) * 3.85, -ang + HALF_PI, -0.22, 3.65, 2.35, 0.42);

    float angIn = ((i + 0.5) / 8.0) * TWO_PI;
    appendCrownLeaf(s, cos(angIn) * 2.25, 16.30, sin(angIn) * 2.25, -angIn + HALF_PI, -0.38, 4.45, 1.85, 0.26);
  }
  addFrustumToShape(s, 0, 18.60, 0, 0.55, 0.002, 2.15, 12, CROWN_METAL);

  // 5. Lower Lotus Base Hub & 32 Herringbone-Ribbed Blades
  addCylinderToShape(s, 0, -11.35, 0, 2.65, 1.55, 20, BRONZE_GOLD);
  addTorusRingToShape(s, 2.78, 0.20, -11.35, 24, GOLD_BRIGHT);

  for (int i = 0; i < 16; i++) {
    float ang1 = (i / 16.0) * TWO_PI;
    appendLowerRotorBlade(s, -11.15, ang1, 22.4, 4.35, 0.24);

    float ang2 = ((i + 0.5) / 16.0) * TWO_PI;
    appendLowerRotorBlade(s, -11.63, ang2, 20.6, 4.10, 0.22);
  }

  s.endShape();
  return s;
}

void rebuildVimanaPetals() {
  float widthScale  = lerp(1.0, petalSpread, 0.38);
  float radialScale = petalSpread;
  float bulgeScale  = lerp(1.0, petalSpread, 0.65);
  float curlScale   = lerp(1.0, petalSpread, 0.85);

  float innerBaseR = 5.35 * lerp(1.0, petalSpread, 0.32);
  float outerBaseR = 6.15 * lerp(1.0, petalSpread, 0.36);

  PShape sMesh = createShape();
  sMesh.beginShape(TRIANGLES);
  sMesh.noStroke();

  addTorusRingToShape(sMesh, innerBaseR, 0.24, -10.15, 36, BRONZE_GOLD);
  addTorusRingToShape(sMesh, outerBaseR, 0.26, -10.30, 36, DARK_BRONZE);
  addFrustumToShape(sMesh, 0, -11.45, 0, 3.45, max(5.25, innerBaseR - 0.10), 2.20, 22, BRONZE_GOLD);

  PShape sLines = createShape();
  sLines.beginShape(LINES);
  sLines.stroke(0xFF3A2614);
  sLines.strokeWeight(1.5);

  for (int i = 0; i < 12; i++) {
    float angIn = (i / 12.0) * TWO_PI;
    appendEnclosingPetal(
      sMesh, sLines,
      cos(angIn) * innerBaseR, -10.15, sin(angIn) * innerBaseR,
      -angIn + HALF_PI, petalLowerAngle,
      14.60, 6.75 * widthScale, 7.35 * radialScale, 0.85 * bulgeScale, 0.42 * curlScale, 0.92
    );

    float angOut = ((i + 0.5) / 12.0) * TWO_PI;
    appendEnclosingPetal(
      sMesh, sLines,
      cos(angOut) * outerBaseR, -10.30, sin(angOut) * outerBaseR,
      -angOut + HALF_PI, petalLowerAngle * 1.18,
      13.85, 7.35 * widthScale, 7.45 * radialScale, 0.98 * bulgeScale, 0.56 * curlScale, 0.98
    );
  }

  sMesh.endShape();
  sLines.endShape();

  vimanaPetalsShape = sMesh;
  vimanaPetalsFiligreeShape = sLines;
}

void updateVimanaMotion() {
  float dt = 1.0 / 30.0;

  dronePropAngle  += droneSpeed * dt;
  float targetAlign = dronesAligned ? 1.0 : 0.0;
  droneAlignBlend   = lerp(droneAlignBlend, targetAlign, 0.12);
  if (abs(droneAlignBlend - targetAlign) < 0.002) {
    droneAlignBlend = targetAlign;
  }

  float orbitRate  = (droneSpeed / 14.0) * 0.85 * (1.0 - droneAlignBlend);
  droneOrbitAngle += orbitRate * dt;

  if (vimanaOrbitMode && flightPath.size() >= 2) {
    int n = flightPath.size();
    float totalArc = scribbleClosedLoop ? (n * PATH_STEP) : ((n - 1) * PATH_STEP);

    flightArcCursor += vimanaFlightSpeed * flightDirSign;
    if (scribbleClosedLoop) {
      while (flightArcCursor >= totalArc) flightArcCursor -= totalArc;
      while (flightArcCursor < 0.0)       flightArcCursor += totalArc;
    } else {
      if (flightArcCursor >= totalArc) {
        flightArcCursor = totalArc;
        flightDirSign = -1;
      } else if (flightArcCursor <= 0.0) {
        flightArcCursor = 0.0;
        flightDirSign = 1;
      }
    }

    float exactIdx = flightArcCursor / PATH_STEP;
    int idx0 = constrain(floor(exactIdx), 0, n - 1);
    int idx1 = scribbleClosedLoop ? ((idx0 + 1) % n) : min(n - 1, idx0 + 1);
    float frac = exactIdx - floor(exactIdx);

    PVector p0 = flightPath.get(idx0);
    PVector p1 = flightPath.get(idx1);

    float targetX = lerp(p0.x, p1.x, frac);
    float targetZ = lerp(p0.z, p1.z, frac);
    float targetY = curveWorldY(lerp(p0.y, p1.y, frac));

    float prevX = vimanaX;
    float prevY = vimanaY;
    float prevZ = vimanaZ;
    float prevHeading = vimanaHeading;

    vimanaX = lerp(vimanaX, targetX, 0.24);
    vimanaY = lerp(vimanaY, targetY, 0.22);
    vimanaZ = lerp(vimanaZ, targetZ, 0.24);

    float dx = vimanaX - prevX;
    float dy = vimanaY - prevY;
    float dz = vimanaZ - prevZ;
    float horizDist = sqrt(dx * dx + dz * dz);

    if (horizDist > 0.02) {
      float targetH = -atan2(dz, dx);
      vimanaHeading = lerpAngle(vimanaHeading, targetH, 0.16);
    }

    float turnDelta = vimanaHeading - prevHeading;
    while (turnDelta < -PI) turnDelta += TWO_PI;
    while (turnDelta >  PI) turnDelta -= TWO_PI;

    // Climb/dive pitch along 3D curve + aerodynamic roll into turns
    float climbPitch = constrain(atan2(dy, max(0.8, horizDist)) * 0.42, -0.26, 0.26);
    float turnBank   = constrain(-turnDelta * 5.2, -0.24, 0.24);

    vimanaBankRoll  = lerp(vimanaBankRoll, climbPitch, 0.14);
    vimanaPitchTilt = lerp(vimanaPitchTilt, turnBank, 0.14);

    if (airTrail.size() == 0 ||
        dist(vimanaX, vimanaY, vimanaZ,
             airTrail.get(airTrail.size() - 1).x,
             airTrail.get(airTrail.size() - 1).y,
             airTrail.get(airTrail.size() - 1).z) > 3.5) {
      airTrail.add(new PVector(vimanaX, vimanaY, vimanaZ));
      if (airTrail.size() > 95) {
        airTrail.remove(0);
      }
    }
  } else {
    vimanaFlightPhase += 0.035;
    vimanaX = lerp(vimanaX, 35.0, 0.06);
    vimanaZ = lerp(vimanaZ, 10.0, 0.06);
    vimanaY = lerp(vimanaY, -vimanaAltitude + sin(vimanaFlightPhase) * 8.0, 0.12);
    vimanaBankRoll  = lerp(vimanaBankRoll, sin(vimanaFlightPhase * 0.7) * 0.016, 0.08);
    vimanaPitchTilt = lerp(vimanaPitchTilt, cos(vimanaFlightPhase * 0.6) * 0.014, 0.08);
  }
}

float lerpAngle(float a, float b, float t) {
  float diff = b - a;
  while (diff < -PI) diff += TWO_PI;
  while (diff >  PI) diff -= TWO_PI;
  return a + diff * t;
}

void appendBigGoldenStage(PShape s) {
  float[] rProf = {
     4.20, 12.60, 12.85, 12.65, 13.75, 13.95, 13.55,
    12.20,  9.70,  9.55,  4.35,  4.10,  4.20
  };
  float[] yProf = {
     0.18,  0.18,  0.00, -0.45, -0.58, -1.05, -1.38,
    -1.62, -1.75, -1.35, -1.35, -0.55,  0.18
  };
  int[] cProf = {
    0xFFFFDF8A, 0xFFF2BE54, 0xFFFFEBAA, 0xFFD4962B,
    0xFFFFE28E, 0xFFE6AC3E, 0xFFB5781C, 0xFF965E14,
    0xFF87510F, 0xFFB87A1E, 0xFF9C6314, 0xFFD6992E,
    0xFFFFDF8A
  };

  int segs = 48;
  for (int i = 0; i < segs; i++) {
    float a0 = (i / (float)segs) * TWO_PI;
    float a1 = ((i + 1) / (float)segs) * TWO_PI;
    float c0 = cos(a0), s0 = sin(a0);
    float c1 = cos(a1), s1 = sin(a1);

    for (int p = 0; p < rProf.length - 1; p++) {
      float rA = rProf[p],     yA = yProf[p];
      float rB = rProf[p + 1], yB = yProf[p + 1];

      int colA = cProf[p];
      int colB = cProf[p + 1];

      if ((p == 2 || p == 4 || p == 5) && (i % 2 == 0)) {
        colA = 0xFFFFF0B8;
        colB = 0xFFC48322;
      } else if (p == 0 && (i % 3 == 0)) {
        colA = 0xFFD9982E;
      }

      addLitTri(s, c0 * rA, yA, s0 * rA, colA, c1 * rA, yA, s1 * rA, colA, c1 * rB, yB, s1 * rB, colB);
      addLitTri(s, c0 * rA, yA, s0 * rA, colA, c1 * rB, yB, s1 * rB, colB, c0 * rB, yB, s0 * rB, colB);
    }
  }
}

void appendFirstDeckRoundStage(PShape s) {
  float[] rProf = {
     8.80, 10.65, 12.55, 12.85, 12.64, 12.80,
    12.20, 10.65,  9.25,  8.80,  8.80
  };
  float[] yProf = {
    -4.60, -4.60, -4.60, -4.74, -4.96, -5.12,
    -5.28, -5.36, -5.22, -5.16, -4.60
  };
  int[] cProf = {
    0xFFE8B44C, 0xFFFFDF8A, 0xFFF2BE54, 0xFFFFEBAA,
    0xFFD4962B, 0xFFFFE28E, 0xFFB5781C, 0xFF965E14,
    0xFFB87A1E, 0xFFD49831, 0xFFE8B44C
  };

  int segs = 48;
  for (int i = 0; i < segs; i++) {
    float a0 = (i / (float)segs) * TWO_PI;
    float a1 = ((i + 1) / (float)segs) * TWO_PI;
    float c0 = cos(a0), s0 = sin(a0);
    float c1 = cos(a1), s1 = sin(a1);

    for (int p = 0; p < rProf.length - 1; p++) {
      float rA = rProf[p],     yA = yProf[p];
      float rB = rProf[p + 1], yB = yProf[p + 1];

      int colA = cProf[p];
      int colB = cProf[p + 1];

      if ((p == 0 || p == 1) && (i % 2 == 0)) {
        colA = lerpColor(colA, 0xFFD4932A, 0.35);
        colB = lerpColor(colB, 0xFFFFF0B8, 0.30);
      } else if ((p == 2 || p == 4) && (i % 2 == 0)) {
        colA = 0xFFFFF2C2;
        colB = 0xFFC48322;
      }

      addLitTri(s, c0 * rA, yA, s0 * rA, colA, c1 * rA, yA, s1 * rA, colA, c1 * rB, yB, s1 * rB, colB);
      addLitTri(s, c0 * rA, yA, s0 * rA, colA, c1 * rB, yB, s1 * rB, colB, c0 * rB, yB, s0 * rB, colB);
    }
  }
}

void appendAnnularDeck(PShape s, float rInner, float rOuter, float yTop, float thickness) {
  float[] rProf = {
    rInner, rOuter, rOuter + 0.16, rOuter - 0.04, rOuter - 0.35,
    rInner + 0.15, rInner - 0.06, rInner
  };
  float[] yProf = {
    yTop, yTop, yTop - thickness * 0.24, yTop - thickness * 0.56, yTop - thickness,
    yTop - thickness, yTop - thickness * 0.50, yTop
  };
  int[] cProf = {
    0xFFE5AF48, 0xFFD49831, 0xFFFFDF8E, 0xFFB87D24,
    0xFF8C5514, 0xFF8C5514, 0xFFC78926, 0xFFE5AF48
  };

  int segs = 40;
  for (int i = 0; i < segs; i++) {
    float a0 = (i / (float)segs) * TWO_PI;
    float a1 = ((i + 1) / (float)segs) * TWO_PI;
    float c0 = cos(a0), s0 = sin(a0);
    float c1 = cos(a1), s1 = sin(a1);

    for (int p = 0; p < rProf.length - 1; p++) {
      float rA = rProf[p],     yA = yProf[p];
      float rB = rProf[p + 1], yB = yProf[p + 1];

      int colA = (p == 0 && i % 2 == 0) ? 0xFF9E3A24 : cProf[p];
      int colB = (p == 0 && i % 2 == 0) ? 0xFF9E3A24 : cProf[p + 1];

      addLitTri(s, c0 * rA, yA, s0 * rA, colA, c1 * rA, yA, s1 * rA, colA, c1 * rB, yB, s1 * rB, colB);
      addLitTri(s, c0 * rA, yA, s0 * rA, colA, c1 * rB, yB, s1 * rB, colB, c0 * rB, yB, s0 * rB, colB);
    }
  }
}

void appendKalashaDome(PShape s) {
  int rings = 22;
  int segs  = 60;

  float[] rRing = new float[rings + 1];
  float[] yRing = new float[rings + 1];

  for (int ir = 0; ir <= rings; ir++) {
    float t = ir / (float)rings;
    yRing[ir] = lerp(2.25, 17.60, t);
    float ovoid = sin(pow(t, 0.82) * PI);
    float waist = 1.0 - 0.14 * exp(-t * t * 18.0);
    rRing[ir] = max(0.002, (8.45 * ovoid + 1.35 * (1.0 - t)) * waist);
  }
  rRing[rings] = 0.0;

  for (int i = 0; i < segs; i++) {
    float a0 = (i / (float)segs) * TWO_PI;
    float a1 = ((i + 1) / (float)segs) * TWO_PI;
    float c0 = cos(a0), s0 = sin(a0);
    float c1 = cos(a1), s1 = sin(a1);

    float u0 = (i % 5) / 5.0;
    float u1 = ((i % 5) + 1) / 5.0;
    float uMid = (u0 + u1) * 0.5;

    for (int ir = 0; ir < rings; ir++) {
      float t0 = ir / (float)rings;
      float t1 = (ir + 1) / (float)rings;

      int colA = domeSurfaceColor(t0, uMid);
      int colB = domeSurfaceColor(t1, uMid);

      float rA = rRing[ir],     yA = yRing[ir];
      float rB = rRing[ir + 1], yB = yRing[ir + 1];

      addLitTri(s, c0 * rA, yA, s0 * rA, colA, c0 * rB, yB, s0 * rB, colB, c1 * rB, yB, s1 * rB, colB);
      addLitTri(s, c0 * rA, yA, s0 * rA, colA, c1 * rB, yB, s1 * rB, colB, c1 * rA, yA, s1 * rA, colA);
    }
  }
}

int domeSurfaceColor(float t, float u) {
  if (t < 0.06) return 0xFF3E2916;
  if (t < 0.12) return 0xFFD99532;
  if (t < 0.18) return 0xFF52351C;
  if (t < 0.22) return 0xFFFFD878;

  if (t < 0.62) {
    float v = (t - 0.22) / 0.40;
    float du = (u - 0.5) * 2.0;
    float dv = (v - 0.5) * 2.0;
    float dist = sqrt(du * du + dv * dv);

    if (dist < 0.22) return 0xFFFFEAA0;
    if (dist < 0.48) return 0xFF3A2412;
    if (dist < 0.74) return 0xFFF4B64C;
    if (dist < 0.90) return 0xFF2D1C0E;
    return 0xFFE5A43C;
  }

  if (t < 0.67) return 0xFF362212;

  if (t < 0.90) {
    float v = (t - 0.67) / 0.23;
    float triWave = 1.0 - abs(u - 0.5) * 2.0;
    float bandDiff = abs(v - triWave);
    if (bandDiff < 0.16) return 0xFF2B1A0D;
    if (v < triWave - 0.16) return 0xFFFFD675;
    return 0xFFC47F22;
  }

  return 0xFF2A221B;
}

PShape buildKalashaDomeFiligreeShape() {
  PShape s = createShape();
  s.beginShape(LINES);
  s.stroke(0xFF2C1B0E);
  s.strokeWeight(1.8);

  int bays = 12;
  for (int b = 0; b < bays; b++) {
    float aMid = ((b + 0.5) / (float)bays) * TWO_PI;
    float aLeft = (b / (float)bays) * TWO_PI;
    float aRight = ((b + 1) / (float)bays) * TWO_PI;

    float cy = 8.45;
    float cr = 8.44;
    int ringPts = 14;
    for (int k = 0; k < ringPts; k++) {
      float th0 = (k / (float)ringPts) * TWO_PI;
      float th1 = ((k + 1) / (float)ringPts) * TWO_PI;
      float ang0 = aMid + cos(th0) * (PI / bays) * 0.82;
      float y0 = cy + sin(th0) * 2.55;
      float ang1 = aMid + cos(th1) * (PI / bays) * 0.82;
      float y1 = cy + sin(th1) * 2.55;
      s.vertex(cos(ang0) * cr, y0, sin(ang0) * cr);
      s.vertex(cos(ang1) * cr, y1, sin(ang1) * cr);
    }

    float rBot = 7.42;
    float rTop = 4.95;
    s.vertex(cos(aLeft) * rBot, 12.65, sin(aLeft) * rBot);
    s.vertex(cos(aMid)  * rTop, 15.75, sin(aMid)  * rTop);
    s.vertex(cos(aMid)  * rTop, 15.75, sin(aMid)  * rTop);
    s.vertex(cos(aRight)* rBot, 12.65, sin(aRight)* rBot);
  }

  s.endShape();
  return s;
}

void appendEnclosingPetal(
  PShape sMesh, PShape sLines,
  float tx, float ty, float tz,
  float rotY, float rotX,
  float heightP, float maxWidth,
  float radialSpread, float bellyBulge,
  float tipCurl, float cupDepth
) {
  int segU = 12;
  int segV = 18;
  float[][] px = new float[segV + 1][segU + 1];
  float[][] py = new float[segV + 1][segU + 1];
  float[][] pz = new float[segV + 1][segU + 1];
  int[][] pcol   = new int[segV + 1][segU + 1];

  float cx = cos(rotX), sx = sin(rotX);
  float cy = cos(rotY), sy = sin(rotY);

  for (int iv = 0; iv <= segV; iv++) {
    float v = iv / (float)segV;

    float widthEnv = sin(pow(v, 0.64) * PI) * (1.10 - 0.14 * v);
    float halfW = maxWidth * 0.5 * max(widthEnv, 0.004);

    float bowlSweep = pow(sin(min(1.0, v * 1.18) * HALF_PI), 0.42) * radialSpread;
    float midCup = sin(v * PI) * bellyBulge;
    float tipOutCurl = pow(max(0.0, (v - 0.72) / 0.28), 1.8) * tipCurl;
    float radialOffset = bowlSweep + midCup + tipOutCurl;

    float ly = v * heightP;

    for (int iu = 0; iu <= segU; iu++) {
      float u = iu / (float)segU;
      float side = (u - 0.5) * 2.0;
      float lx = side * halfW;

      float concave = (1.0 - side * side) * cupDepth * sin(v * PI);
      float midribRidge = exp(-side * side * 38.0) * 0.28 * (1.0 - v * 0.25);
      float borderRidge = (abs(side) > 0.84) ? 0.14 : 0.0;
      float lz = radialOffset + concave + midribRidge + borderRidge;

      float y1 = ly * cx - lz * sx;
      float z1 = ly * sx + lz * cx;

      px[iv][iu] = tx + lx * cy + z1 * sy;
      py[iv][iu] = ty + y1;
      pz[iv][iu] = tz - lx * sy + z1 * cy;

      int col = lerpColor(0xFFD8A046, IVORY_PEARL, sin(v * PI * 0.92));
      if (abs(side) > 0.83) {
        col = lerpColor(DARK_BRONZE, BRONZE_GOLD, 0.35);
      } else if (abs(side) < 0.09) {
        col = DARK_BRONZE;
      } else {
        float scroll = sin(v * 22.0 + abs(side) * 9.0) * cos(side * 14.0 - v * 10.0);
        if (scroll > 0.42) {
          col = lerpColor(col, 0xFF6B4A24, 0.52);
        }
      }
      pcol[iv][iu] = col;
    }
  }

  for (int iv = 0; iv < segV; iv++) {
    for (int iu = 0; iu < segU; iu++) {
      addLitTri(
        sMesh,
        px[iv][iu],     py[iv][iu],     pz[iv][iu],     pcol[iv][iu],
        px[iv][iu + 1], py[iv][iu + 1], pz[iv][iu + 1], pcol[iv][iu + 1],
        px[iv + 1][iu + 1], py[iv + 1][iu + 1], pz[iv + 1][iu + 1], pcol[iv + 1][iu + 1]
      );
      addLitTri(
        sMesh,
        px[iv][iu],     py[iv][iu],     pz[iv][iu],     pcol[iv][iu],
        px[iv + 1][iu + 1], py[iv + 1][iu + 1], pz[iv + 1][iu + 1], pcol[iv + 1][iu + 1],
        px[iv + 1][iu], py[iv + 1][iu], pz[iv + 1][iu], pcol[iv + 1][iu]
      );
    }

    int[] lineCols = {0, segU / 2, segU};
    for (int k = 0; k < lineCols.length; k++) {
      int cIdx = lineCols[k];
      sLines.vertex(px[iv][cIdx], py[iv][cIdx] + 0.03, pz[iv][cIdx]);
      sLines.vertex(px[iv + 1][cIdx], py[iv + 1][cIdx] + 0.03, pz[iv + 1][cIdx]);
    }
  }
}

void appendLowerRotorBlade(
  PShape s,
  float yOffset, float rotY,
  float lengthB, float maxWidth, float camber
) {
  int segU = 8;
  int segV = 14;
  float[][] px = new float[segV + 1][segU + 1];
  float[][] py = new float[segV + 1][segU + 1];
  float[][] pz = new float[segV + 1][segU + 1];
  int[][] pcol   = new int[segV + 1][segU + 1];

  float ca = cos(rotY);
  float sa = sin(rotY);

  for (int iv = 0; iv <= segV; iv++) {
    float v = iv / (float)segV;
    float widthEnv = sin(pow(v, 0.65) * PI) * (1.06 - 0.16 * v);
    float halfW = maxWidth * 0.5 * max(widthEnv, 0.004);

    float r = 2.0 + v * lengthB;
    float yCurve = -sin(v * PI * 0.85) * 0.42 + pow(v, 2.2) * 0.22;

    for (int iu = 0; iu <= segU; iu++) {
      float u = iu / (float)segU;
      float side = (u - 0.5) * 2.0;
      float lx = side * halfW;

      float arch = (1.0 - side * side) * camber * sin(v * PI);
      float pitchTilt = side * halfW * 0.14;
      float ridge = exp(-side * side * 36.0) * 0.13 * (1.0 - v * 0.35);
      float featherRib = sin((v * 28.0 - abs(side) * 6.5) * PI) * 0.025 * (1.0 - abs(side));
      float ly = yCurve + arch + pitchTilt + ridge + featherRib;

      px[iv][iu] = lx * ca + r * sa;
      py[iv][iu] = yOffset + ly;
      pz[iv][iu] = -lx * sa + r * ca;

      int col = lerpColor(0xFF6E4718, 0xFFE8B44C, v);
      if (abs(side) < 0.13 || abs(side) > 0.88) {
        col = 0xFFFFE599;
      } else if (sin((v * 28.0 - abs(side) * 6.5) * PI) > 0.25) {
        col = lerpColor(col, 0xFF3E2912, 0.45);
      }
      pcol[iv][iu] = col;
    }
  }

  for (int iv = 0; iv < segV; iv++) {
    for (int iu = 0; iu < segU; iu++) {
      addLitTri(
        s,
        px[iv][iu],     py[iv][iu],     pz[iv][iu],     pcol[iv][iu],
        px[iv + 1][iu + 1], py[iv + 1][iu + 1], pz[iv + 1][iu + 1], pcol[iv + 1][iu + 1],
        px[iv][iu + 1], py[iv][iu + 1], pz[iv][iu + 1], pcol[iv][iu + 1]
      );
      addLitTri(
        s,
        px[iv][iu],     py[iv][iu],     pz[iv][iu],     pcol[iv][iu],
        px[iv + 1][iu], py[iv + 1][iu], pz[iv + 1][iu], pcol[iv + 1][iu],
        px[iv + 1][iu + 1], py[iv + 1][iu + 1], pz[iv + 1][iu + 1], pcol[iv + 1][iu + 1]
      );
    }
  }
}

void appendCrownLeaf(
  PShape s,
  float tx, float ty, float tz,
  float rotY, float rotX,
  float h, float w, float curveOut
) {
  float[] lx = {-w * 0.5,  w * 0.5, 0.0,       0.0};
  float[] ly = { 0.0,      0.0,     h * 0.55,  h};
  float[] lz = { 0.0,      0.0,     curveOut, -0.45};

  float cx = cos(rotX), sx = sin(rotX);
  float cy = cos(rotY), sy = sin(rotY);

  float[] wx = new float[4];
  float[] wy = new float[4];
  float[] wz = new float[4];

  for (int i = 0; i < 4; i++) {
    float y1 = ly[i] * cx - lz[i] * sx;
    float z1 = ly[i] * sx + lz[i] * cx;
    wx[i] = tx + lx[i] * cy + z1 * sy;
    wy[i] = ty + y1;
    wz[i] = tz - lx[i] * sy + z1 * cy;
  }

  addLitTri(s, wx[0], wy[0], wz[0], 0xFF3E352F, wx[1], wy[1], wz[1], 0xFF3E352F, wx[2], wy[2], wz[2], 0xFF8C7352);
  addLitTri(s, wx[1], wy[1], wz[1], 0xFF3E352F, wx[3], wy[3], wz[3], 0xFFD9B266, wx[2], wy[2], wz[2], 0xFF8C7352);
  addLitTri(s, wx[3], wy[3], wz[3], 0xFFD9B266, wx[0], wy[0], wz[0], 0xFF3E352F, wx[2], wy[2], wz[2], 0xFF8C7352);
  addLitTri(s, wx[0], wy[0], wz[0], 0xFF241E1A, wx[3], wy[3], wz[3], 0xFF5A4C3E, wx[1], wy[1], wz[1], 0xFF241E1A);
}

void drawPushpakaVimana() {
  pushMatrix();
  translate(vimanaX, vimanaY, vimanaZ);
  rotateY(vimanaHeading);
  rotateZ(vimanaBankRoll);
  rotateX(vimanaPitchTilt);

  // Convert from Vimana meter space (+Y up) to Processing world space (-Y up)
  scale(vimanaScale, -vimanaScale, vimanaScale);

  // 1. Complete stationary Vimana superstructure in 1 batched GPU draw call
  shape(vimanaBodyShape);

  // 2. Stationary 24 bronze-rimmed ivory filigree lotus petals
  shape(vimanaPetalsShape);

  noLights();
  shape(vimanaDomeFiligreeShape);
  shape(vimanaPetalsFiligreeShape);
  applySceneLights();

  // 3. Standing woman in traditional saree on First Deck terrace
  pushMatrix();
  translate(0, -4.60, 0);
  drawVimanaWoman();
  popMatrix();

  // 4. Orbiting / aligned quad-rotor Pushpaka escort drones
  drawVimanaEscortDrones();

  // 5. Ambient golden vortex wisps around escort drone ring
  if (droneCount > 0 && droneSpeed > 0.2 && droneAlignBlend < 0.85) {
    noLights();
    float vSpin = (0.02 + droneSpeed * 0.004);
    stroke(255, 224, 150, 120 * (1.0 - droneAlignBlend));
    strokeWeight(1.6);
    for (int i = 0; i < vimanaVortex.size(); i++) {
      VimanaVortexParticle vp = vimanaVortex.get(i);
      vp.angle += vSpin * vp.speedFactor;
      float rw = (droneOrbitRadius - 2.5) + (vp.radius - 20.0) * 0.55 + sin(frameNumber * 0.06 + vp.phase) * 0.6;
      float vx0 = cos(vp.angle) * rw;
      float vz0 = sin(vp.angle) * rw;
      float vy0 = vp.yBase + sin(frameNumber * 0.08 + vp.phase) * 0.45;
      float vx1 = cos(vp.angle - 0.16) * rw;
      float vz1 = sin(vp.angle - 0.16) * rw;
      line(vx0, vy0, vz0, vx1, vy0 - 0.10, vz1);
    }
    noStroke();
    applySceneLights();
  }

  popMatrix();
}

void drawHorizontalGlowRing(float rad, float yPos) {
  pushMatrix();
  translate(0, yPos, 0);
  rotateX(HALF_PI);
  ellipse(0, 0, rad * 2.0, rad * 2.0);
  popMatrix();
}

void drawVimanaEscortDrones() {
  int activeCount = constrain(droneCount, 0, 27);
  if (activeCount <= 0) return;

  int orbitTiers = (activeCount > 18) ? 3 : ((activeCount > 10) ? 2 : 1);

  float gridSpacing = droneLineMode ? 3.4 : 4.4;
  float formCenterX = droneOrbitRadius + 8.5;
  float formCenterY = 2.5;
  float formCenterZ = 0.0;
  float hoverPulse  = sin(frameNumber * 0.05) * 0.35;

  for (int d = 0; d < activeCount; d++) {
    float phase = (d / (float)activeCount) * TWO_PI;
    int tierIdx = d % orbitTiers;
    float tierOffsetR = (orbitTiers == 1) ? 0.0 : ((tierIdx - (orbitTiers - 1) * 0.5) * 2.4);
    float tierOffsetY = (orbitTiers == 1) ? 0.0 : (((orbitTiers - 1) * 0.5 - tierIdx) * 3.2);
    float dirSign     = (orbitTiers > 1 && (tierIdx % 2 == 1)) ? -0.85 : 1.0;

    float ang    = droneOrbitAngle * dirSign + phase;
    float orbitR = droneOrbitRadius + tierOffsetR + sin(frameNumber * 0.04 + phase) * 1.0;
    float orbY   = -3.4 + tierOffsetY + sin(frameNumber * 0.055 + phase * 2.0) * 1.9;
    float orbX   = cos(ang) * orbitR;
    float orbZ   = sin(ang) * orbitR;

    float orbYaw   = -ang + ((dirSign > 0) ? PI : 0.0);
    float orbRoll  = -0.18 * dirSign;
    float orbPitch = 0.08;

    int ix, iy, iz;
    float alnX, alnY, alnZ;

    if (!droneLineMode) {
      ix = d % 3;
      iy = (d / 3) % 3;
      iz = (d / 9) % 3;

      alnX = formCenterX + (ix - 1.0) * gridSpacing;
      alnY = formCenterY + (iy - 1.0) * gridSpacing + hoverPulse;
      alnZ = formCenterZ + (iz - 1.0) * gridSpacing;
    } else {
      ix = 0;
      iy = 0;
      iz = d;

      alnX = formCenterX;
      alnY = formCenterY + hoverPulse;
      alnZ = formCenterZ + (d - (activeCount - 1) * 0.5) * gridSpacing;
    }

    droneGridX[d] = ix;
    droneGridY[d] = iy;
    droneGridZ[d] = iz;

    float dx = lerp(orbX, alnX, droneAlignBlend);
    float dy = lerp(orbY, alnY, droneAlignBlend);
    float dz = lerp(orbZ, alnZ, droneAlignBlend);

    dronePosX[d] = dx;
    dronePosY[d] = dy;
    dronePosZ[d] = dz;

    float curYaw   = lerpAngle(orbYaw,   0.0, droneAlignBlend);
    float curRoll  = lerp(orbRoll,       0.0, droneAlignBlend);
    float curPitch = lerp(orbPitch,      0.0, droneAlignBlend);

    pushMatrix();
    translate(dx, dy, dz);
    rotateY(curYaw);
    rotateZ(curRoll);
    rotateX(curPitch);

    int ledCoreCol = GOLD_BRIGHT;
    int ringCol    = 0xFF8CFFDF;
    if (droneAlignBlend > 0.15) {
      float wave = sin(frameNumber * 0.11 - (ix + iy + iz) * 0.95);
      if (wave > 0.33) {
        ledCoreCol = 0xFF5CF6FF;
        ringCol    = 0xFF7DF9FF;
      } else if (wave < -0.33) {
        ledCoreCol = 0xFFFF66D9;
        ringCol    = 0xFFFF8AE2;
      } else {
        ledCoreCol = 0xFFFFE066;
        ringCol    = 0xFF7DFFAE;
      }
    }

    noStroke();
    fill(BRONZE_GOLD);
    cylinderMesh(0.85, 0.65, 12);
    fill(ledCoreCol);
    sphereDetail(8);
    pushMatrix();
    translate(0, 0.48, 0);
    sphere(0.68);
    popMatrix();

    if (droneAlignBlend > 0.25) {
      fill(red(ledCoreCol), green(ledCoreCol), blue(ledCoreCol), 85 * droneAlignBlend);
      pushMatrix();
      translate(0, 0.48, 0);
      sphere(1.08);
      popMatrix();
    }

    pushMatrix();
    translate(0, 1.25, 0);
    fill(CROWN_METAL);
    coneMesh(0.18, 0.55, 8);
    popMatrix();

    drawVimanaTorusRing(0.95, 0.08, -0.34, 12, ringCol);

    float propSpin = dronePropAngle * 4.2 + phase * (1.0 - droneAlignBlend);
    for (int a = 0; a < 4; a++) {
      float armAng = PI * 0.25 + a * HALF_PI;
      float ax = cos(armAng) * 1.55;
      float az = sin(armAng) * 1.55;

      pushMatrix();
      rotateY(-armAng);
      boxAt(0.82, 0.08, 0, 1.55, 0.12, 0.14, DARK_BRONZE);
      popMatrix();

      pushMatrix();
      translate(ax, 0.12, az);
      noStroke();
      fill(GOLD);
      cylinderMesh(0.20, 0.28, 8);

      pushMatrix();
      translate(0, 0.18, 0);
      rotateY(propSpin * ((a % 2 == 0) ? 1.0 : -1.0));
      boxAt(0, 0, 0, 1.45, 0.04, 0.16, GOLD_BRIGHT);
      boxAt(0, 0, 0, 0.16, 0.04, 1.45, BRONZE_GOLD);
      popMatrix();

      if (droneSpeed > 0.5) {
        noFill();
        stroke(150, 242, 255, 135);
        strokeWeight(1.2);
        drawHorizontalGlowRing(0.76, 0.18);
        noStroke();
      }

      popMatrix();
    }

    popMatrix();
  }

  if (droneAlignBlend > 0.15 && activeCount > 1) {
    noLights();
    for (int i = 0; i < activeCount; i++) {
      for (int j = i + 1; j < activeCount; j++) {
        int manhattan = abs(droneGridX[i] - droneGridX[j])
                      + abs(droneGridY[i] - droneGridY[j])
                      + abs(droneGridZ[i] - droneGridZ[j]);
        if (manhattan == 1) {
          if (droneGridX[i] != droneGridX[j]) {
            stroke(95, 240, 255, 175 * droneAlignBlend);
          } else if (droneGridY[i] != droneGridY[j]) {
            stroke(255, 218, 105, 175 * droneAlignBlend);
          } else {
            stroke(125, 255, 185, 175 * droneAlignBlend);
          }
          strokeWeight(1.8);
          line(dronePosX[i], dronePosY[i], dronePosZ[i],
               dronePosX[j], dronePosY[j], dronePosZ[j]);
        }
      }
    }

    if (!droneLineMode) {
      float halfCube = gridSpacing;
      float cx = formCenterX;
      float cy = formCenterY + hoverPulse;
      float cz = formCenterZ;

      pushMatrix();
      translate(cx, cy, cz);
      noFill();
      stroke(145, 245, 255, 95 * droneAlignBlend);
      strokeWeight(1.2);
      box(halfCube * 2.0, halfCube * 2.0, halfCube * 2.0);
      popMatrix();
    }
    noStroke();
    applySceneLights();
  }
}

void drawVimanaWoman() {
  float womanAngle  = 1.18;
  float womanRadius = 11.45;

  pushMatrix();
  translate(cos(womanAngle) * womanRadius, 0.0, sin(womanAngle) * womanRadius);
  rotateY(-womanAngle + HALF_PI - 0.24);

  int skinCol    = 0xFFD99B72;
  int sareeCol   = 0xFFD98A3C;
  int blouseCol  = 0xFFB84A18;
  int hairCol    = 0xFF171210;
  int sindoorCol = 0xFFD91616;

  boxAt(-0.095, 0.02, 0.02, 0.08, 0.035, 0.20, skinCol);
  boxAt( 0.095, 0.02, 0.02, 0.08, 0.035, 0.20, skinCol);

  pushMatrix();
  translate(0, 0.495, 0);
  scale(1.08, 1.0, 0.86);
  noStroke();
  fill(sareeCol);
  frustumCylinderMesh(0.21, 0.155, 0.93, 14);
  popMatrix();
  drawVimanaTorusRing(0.195, 0.014, 0.065, 16, GOLD_BRIGHT);

  pushMatrix();
  translate(0, 0.96, 0);
  scale(1.0, 1.0 + sin(frameNumber * 0.07) * 0.008, 1.0);

  pushMatrix();
  translate(0, 0.19, 0);
  scale(1.12, 1.0, 0.82);
  noStroke();
  fill(blouseCol);
  frustumCylinderMesh(0.152, 0.178, 0.38, 14);
  popMatrix();

  pushMatrix();
  translate(-0.01, 0.20, 0.01);
  rotateZ(-0.34);
  scale(1.15, 1.0, 0.88);
  noStroke();
  fill(sareeCol);
  cylinderMesh(0.168, 0.42, 14);
  popMatrix();

  float flutter = sin(frameNumber * 0.15) * 0.08;
  pushMatrix();
  translate(-0.14, 0.02, -0.17);
  rotateX(0.18 + flutter);
  rotateY(0.32);
  boxAt(0, -0.10, 0, 0.30, 0.72, 0.018, sareeCol);
  popMatrix();

  pushMatrix();
  translate(0.21, 0.24, 0.08);
  rotateX(-0.55);
  rotateZ(-0.22);
  fill(skinCol);
  cylinderMesh(0.040, 0.28, 8);
  popMatrix();

  pushMatrix();
  translate(0.25, 0.11, 0.25);
  rotateX(-1.12);
  fill(skinCol);
  cylinderMesh(0.032, 0.27, 8);
  popMatrix();
  boxAt(0.255, 0.085, 0.33, 0.072, 0.022, 0.072, GOLD_BRIGHT);

  pushMatrix();
  translate(-0.20, 0.14, 0.04);
  rotateX(-0.22);
  rotateZ(0.14);
  fill(skinCol);
  cylinderMesh(0.036, 0.46, 8);
  popMatrix();

  pushMatrix();
  translate(0, 0.42, 0.01);
  fill(skinCol);
  cylinderMesh(0.050, 0.10, 10);
  popMatrix();
  drawVimanaTorusRing(0.078, 0.010, 0.35, 14, 0xFF2B1810);

  pushMatrix();
  translate(0, 0.56, 0.015);
  rotateY(sin(frameNumber * 0.025) * 0.14);
  rotateX(-0.14);

  noStroke();
  fill(skinCol);
  sphereDetail(10);
  sphere(0.102);

  boxAt(0, 0.038, 0.098, 0.012, 0.012, 0.008, sindoorCol);
  boxAt(0, 0.094, 0.055, 0.010, 0.014, 0.050, sindoorCol);

  pushMatrix();
  translate(0, 0.015, -0.022);
  fill(hairCol);
  sphereDetail(10);
  sphere(0.106);
  translate(0, -0.035, -0.092);
  sphere(0.056);
  popMatrix();

  popMatrix();
  popMatrix();
  popMatrix();
}

void drawVimanaTorusRing(float majorR, float minorR, float yPos, int segs, int col) {
  noStroke();
  fill(col);
  for (int i = 0; i < segs; i++) {
    float a0 = (i / (float)segs) * TWO_PI;
    float a1 = ((i + 1) / (float)segs) * TWO_PI;
    float mx = cos((a0 + a1) * 0.5) * majorR;
    float mz = sin((a0 + a1) * 0.5) * majorR;
    float segLen = 2.0 * majorR * sin(PI / segs) + minorR * 0.5;
    pushMatrix();
    translate(mx, yPos, mz);
    rotateY(-(a0 + a1) * 0.5 + HALF_PI);
    box(segLen, minorR * 2.0, minorR * 2.0);
    popMatrix();
  }
}

void cylinderMesh(float r, float h, int segs) {
  frustumCylinderMesh(r, r, h, segs);
}

void frustumCylinderMesh(float rBot, float rTop, float h, int segs) {
  float y0 = -h * 0.5;
  float y1 =  h * 0.5;
  beginShape(QUAD_STRIP);
  for (int i = 0; i <= segs; i++) {
    float a = (i / (float)segs) * TWO_PI;
    float ca = cos(a);
    float sa = sin(a);
    normal(ca, 0, sa);
    vertex(ca * rTop, y1, sa * rTop);
    vertex(ca * rBot, y0, sa * rBot);
  }
  endShape();
}

void coneMesh(float rBot, float h, int segs) {
  frustumCylinderMesh(rBot, 0.002, h, segs);
}

// ============================================================
// NIGHT SKY: STARS AND MOON ON BACKSIDE OF HOUSE (-Z)
// ============================================================

void createStars() {
  stars.clear();
  for (int i = 0; i < 65; i++) {
    float a = random(TWO_PI);
    float r = random(760, 960);
    float sx = cos(a) * r;
    float sz = sin(a) * r;
    float sy = random(-860, -190);
    stars.add(new SkyStar(sx, sy, sz));
  }
}

void drawMoonAndStars() {
  noStroke();
  for (int i = 0; i < stars.size(); i++) {
    SkyStar st = stars.get(i);
    float tw = 160 + 85 * sin(frameNumber * 0.05 + st.phase);
    fill(235, 242, 255, tw);
    pushMatrix();
    translate(st.x, st.y, st.z);
    box(st.size, st.size, st.size);
    popMatrix();
  }

  float mx = -140;
  float my = -720;
  float mz = -460;

  pushMatrix();
  translate(mx, my, mz);
  noStroke();

  fill(175, 205, 255, 32);
  sphereDetail(10);
  sphere(62);

  fill(255, 245, 210, 70);
  sphere(42);

  fill(255, 249, 226);
  sphereDetail(14);
  sphere(28);

  fill(228, 220, 194, 130);
  pushMatrix();
  translate(-8, -5, 20);
  sphereDetail(8);
  sphere(8.5);
  popMatrix();

  pushMatrix();
  translate(9, 6, 19);
  sphereDetail(8);
  sphere(6.0);
  popMatrix();

  popMatrix();
}

// ============================================================
// GROUND, ROAD AND FRONT COURTYARD
// ============================================================

void drawGround() {
  float soilLeftX = min(-580, leftWallStartX - 80);
  float soilRightX = 580;
  float soilW = soilRightX - soilLeftX;
  float soilCX = (soilLeftX + soilRightX) * 0.5;

  boxAt(soilCX, 10, 30, soilW, 20, 860, SOIL);
  boxAt(soilCX, 13, 475, soilW + 180, 10, 180, ROAD);

  float curbLeftX = leftWallStartX - 40;
  float curbRightX = 540;
  boxAt((curbLeftX + curbRightX) * 0.5, 4, 342, curbRightX - curbLeftX, 8, 66, CREAM_DARK);

  boxAt(110, 0, 248, 355, 4, 235, TILE);
  boxAt(-40, 0, 230, 78, 4, 210, TILE);
  boxAt(-300, 0, 196, 92, 4, 152, TILE);
  // Extended rear concrete patio apron covering behind the enclosed west ground room
  boxAt(35, 0, -210, 570, 4, 110, CREAM_DARK);

  noLights();
  stroke(120, 72, 57);
  strokeWeight(1);

  for (int i = 0; i <= 12; i++) {
    float x = -65 + i * 29;
    line(x, -2.5, 132, x, -2.5, 362);
  }
  for (int i = 0; i <= 8; i++) {
    float z = 135 + i * 28;
    line(-65, -2.5, z, 285, -2.5, z);
  }
  noStroke();
  applySceneLights();
}

// ============================================================
// COMPLETE HOUSE ASSEMBLY
// ============================================================

void drawHouse() {
  drawMainGroundBuilding();
  drawWestGroundRoom();
  drawLeftTower();
  drawUpperBuilding();
  drawTerraceCanopy();
  drawExternalStaircase();

  drawGroundFloorVeranda();
  drawGroundFloorWindows();

  drawUpperWindows();
  drawChamferedBalcony();
  drawRoofDetails();
  drawRearAndSideDetails();
}

void drawMainGroundBuilding() {
  boxAt(150, -68, -22, 380, 136, 274, CREAM);
  boxAt(258, -68, 117, 164, 136, 8, TEAL);
  boxAt(150, 2, -22, 396, 8, 290, CREAM_DARK);
  boxAt(342, -68, 45, 5, 136, 150, TEAL);
}

// Enclosed ground-floor room between Left Tower (X = -250) and Main Building (X = -40)
// underneath the terrace slab (Y = -144..0) with zero free open space
void drawWestGroundRoom() {
  // Main enclosed ground room volume (X = -251..-39, Y = -146..0, Z = -150..35)
  boxAt(-145.0, -73.0, -57.5, 212.0, 146.0, 185.0, CREAM);
  // Forward wing under upper staircase landing (X = -251..-155, Y = -146..0, Z = 35..74)
  boxAt(-203.0, -73.0,  54.5,  96.0, 146.0,  39.0, CREAM);

  // Matching ground plinth & upper cornice trim
  boxAt(-145.0,   2.0, -57.5, 214.0,   8.0, 191.0, CREAM_DARK);
  boxAt(-203.0,   2.0,  54.5,  98.0,   8.0,  41.0, CREAM_DARK);
  boxAt(-145.0, -144.0, -150.0, 212.0,  6.0,   6.0, CREAM_LIGHT);

  // Rear facade architectural teal accent & two windows facing -Z
  boxAt(-218.0, -73.0, -150.5, 36.0, 146.0, 4.0, TEAL);

  pushMatrix();
  translate(-100.0, -66.0, -151.0);
  rotateY(PI);
  drawWindow(0, 0, 0, 50, 60, GLASS_GREEN, false);
  popMatrix();

  pushMatrix();
  translate(-172.0, -66.0, -151.0);
  rotateY(PI);
  drawWindow(0, 0, 0, 46, 60, GLASS, false);
  popMatrix();
}

void drawLeftTower() {
  float frontZ = 79.0;
  float depthZ = frontZ - towerRearZ;
  float centerZ = (frontZ + towerRearZ) * 0.5;

  boxAt(-300, -135, centerZ, 100, 270, depthZ, CREAM);
  boxAt(-300, -4,   centerZ, 108, 8, depthZ + 8,  CREAM_DARK);
  boxAt(-300, -124, centerZ, 110, 8, depthZ + 10, CREAM_LIGHT);
  boxAt(-300, -272, centerZ, 112, 10, depthZ + 12, CREAM_LIGHT);

  drawDoor(-300, -64, 80, 48, 92, TEAL_DARK);

  boxAt(-300, -15, 86,  60, 6, 14, CREAM_LIGHT);
  boxAt(-300, -9,  93,  68, 6, 28, CREAM_DARK);
  boxAt(-300, -3,  100, 76, 6, 42, CREAM_LIGHT);

  boxAt(-300, -197, 80, 90, 132, 6, TEAL);

  drawTowerLatticeBay(-300, -229, 84);
  drawTowerLatticeBay(-300, -165, 84);

  boxAt(-352, -124, centerZ, 6, 8, depthZ + 10, CREAM_LIGHT);
}

void drawTowerLatticeBay(float cx, float cy, float z) {
  float ox = 25;
  float oy = 18;
  boxAt(cx - ox, cy - oy, z, 28, 22, 4, CREAM_LIGHT);
  boxAt(cx + ox, cy - oy, z, 28, 22, 4, CREAM_LIGHT);
  boxAt(cx - ox, cy + oy, z, 28, 22, 4, CREAM_LIGHT);
  boxAt(cx + ox, cy + oy, z, 28, 22, 4, CREAM_LIGHT);

  int glowCol = nightMode ? 0xFFFFDF94 : CREAM_DARK;
  boxAt(cx, cy, z + 1, 22, 22, 4, glowCol);

  noLights();
  stroke(CREAM_LIGHT);
  strokeWeight(2.2);
  noFill();
  pushMatrix();
  translate(cx, cy, z + 4);
  rectMode(CENTER);
  rect(0, 0, 22, 22);
  line(-4, -11, -4, 11);
  line( 4, -11,  4, 11);
  line(-11, -4, 11, -4);
  line(-11,  4, 11,  4);
  rectMode(CORNER);
  popMatrix();
  noStroke();
  applySceneLights();
}

void drawUpperBuilding() {
  boxAt(155, -215, -18, 370, 160, 270, CREAM);
  boxAt(-140, -210, 10, 220, 120, 14, CREAM);
  drawDoor(-222, -198, 18, 38, 86, TEAL_DARK);
  boxAt(250, -215, 119, 180, 158, 10, TEAL);
  boxAt(238, -333, -10, 204, 66, 266, TEAL);
  boxAt(238, -368, -10, 212, 8, 276, CREAM_LIGHT);
  boxAt(134, -333, -10, 8, 66, 266, CREAM);
  drawPeakedDiamond(238, -333, 126, 33, CREAM_LIGHT, TEAL_DARK, true);
}

void drawTerraceCanopy() {
  boxAt(-97.5, -272, -29, 305, 8, 230, ROOF);
  boxAt(-97.5, -272,  86, 312, 8, 8, ROOF_LIGHT);
  boxAt(-97.5, -272, -144, 312, 8, 8, ROOF_LIGHT);

  noLights();
  stroke(95, 104, 110);
  strokeWeight(2);
  for (int i = 0; i <= 30; i++) {
    float x = -248 + i * 10;
    line(x, -277, -143, x, -277, 85);
  }
  noStroke();
  applySceneLights();

  float[] postX = {-242, -135, -35, 50};
  for (int i = 0; i < postX.length; i++) {
    boxAt(postX[i], -214,  80, 5, 116, 5, ROOF);
    boxAt(postX[i], -214, -138, 5, 116, 5, ROOF);
  }

  boxAt(-97.5, -264, 80, 305, 6, 6, ROOF_LIGHT);
}

void drawExternalStaircase() {
  boxAt(-105, -150, -22, 290, 12, 256, CREAM_DARK);
  boxAt(-202.5, -91, 90, 95, 182, 32, CREAM);
  boxAt(-202.5, -184, 90, 96, 5, 36, CREAM_LIGHT);

  float zF = 106;
  float zB = 74;

  noStroke();
  fill(CREAM);

  beginShape(QUADS);
  normal(0, 0, 1);
  vertex(-155, -182, zF);
  vertex(-15,   -6,  zF);
  vertex(-15,    0,  zF);
  vertex(-155,   0,  zF);
  endShape();

  beginShape(QUADS);
  normal(0, 0, -1);
  vertex(-155, -182, zB);
  vertex(-155,   0,  zB);
  vertex(-15,    0,  zB);
  vertex(-15,   -6,  zB);
  endShape();

  beginShape(QUADS);
  normal(1, 0, 0);
  vertex(-15, -6, zF);
  vertex(-15, -6, zB);
  vertex(-15,  0, zB);
  vertex(-15,  0, zF);
  endShape();

  float dx = 140;
  float dy = 176;
  float slopeLen = sqrt(dx * dx + dy * dy);
  float slopeAngle = atan2(dy, dx);

  pushMatrix();
  translate(-85, -94, 90);
  rotateZ(slopeAngle);
  boxAt(0, -2, 0, slopeLen + 4, 6, 36, CREAM_LIGHT);
  boxAt(0,  3, 0, slopeLen + 4, 3, 35, TEAL);
  popMatrix();

  for (int i = 0; i < 12; i++) {
    float t = i / 11.0;
    float sx = lerp(-152, -22, t);
    float sy = lerp(-150, -10, t);
    boxAt(sx, sy + 5, 55, 18, 10, 38, CREAM_DARK);
    boxAt(sx, sy, 55, 19, 3, 39, CREAM_LIGHT);
  }
}

void drawGroundFloorVeranda() {
  boxAt(12, -66, 188, 22, 132, 22, TEAL_DARK);
  boxAt(12, -129, 188, 30, 8, 30, CREAM_LIGHT);
  boxAt(12, -4, 188, 30, 8, 30, CREAM_DARK);
  boxAt(12, -120, 199, 24, 3, 3, GOLD_DARK);

  boxAt(172, -66, 132, 22, 132, 22, TEAL_DARK);
  boxAt(172, -129, 132, 28, 7, 28, CREAM_LIGHT);
  boxAt(172, -4, 132, 28, 7, 28, CREAM_DARK);

  noLights();
  stroke(GLASS_GREEN);
  strokeWeight(2.2);
  for (float gx = 32; gx <= 158; gx += 12) {
    line(gx, -128, 174, gx, -4, 174);
  }
  for (float gy = -110; gy <= -20; gy += 30) {
    line(26, gy, 174, 162, gy, 174);
  }
  noStroke();
  applySceneLights();

  if (nightMode) {
    boxAt(95, -126, 150, 12, 5, 12, 0xFFFFF2B8);
  } else {
    boxAt(95, -126, 150, 12, 5, 12, WHITE);
  }
}

void drawGroundFloorWindows() {
  drawWindow(-12, -62, 117, 52, 64, GLASS_GREEN, true);

  drawDoor(95, -64, 117, 52, 92, TEAL_DARK);
  boxAt(95, -15, 122, 62, 6, 14, CREAM_LIGHT);
  boxAt(95, -9,  129, 70, 6, 28, CREAM_DARK);
  boxAt(95, -3,  136, 78, 6, 42, CREAM_LIGHT);

  boxAt(205, -62, 122, 34, 48, 5, CREAM_LIGHT);
  boxAt(205, -62, 125, 28, 42, 2, CREAM_DARK);

  drawWindow(282, -62, 122, 58, 66, GLASS, true);
}

void drawUpperWindows() {
  drawWindow(252, -218, 125, 52, 66, GLASS, false);
  drawWindow(55, -205, 58, 44, 62, GLASS_GREEN, true);
  drawWindow(118, -205, 118, 34, 62, GLASS_GREEN, false);
}

void drawWindow(
  float x, float y, float z,
  float w, float h, int glassCol,
  boolean threeCols
) {
  int pane = (nightMode && glassCol == GLASS_GREEN) ? 0xFF7AD296 : glassCol;
  boxAt(x, y, z, w, h, 4, pane);

  boxAt(x, y - h / 2, z + 3, w + 8, 5, 6, CREAM_LIGHT);
  boxAt(x, y + h / 2, z + 3, w + 8, 5, 6, CREAM_LIGHT);
  boxAt(x - w / 2, y, z + 3, 5, h + 6, 6, CREAM_LIGHT);
  boxAt(x + w / 2, y, z + 3, 5, h + 6, 6, CREAM_LIGHT);

  if (threeCols) {
    boxAt(x - w / 6, y, z + 5, 3, h, 3, CREAM_DARK);
    boxAt(x + w / 6, y, z + 5, 3, h, 3, CREAM_DARK);
  } else {
    boxAt(x, y, z + 5, 3, h, 3, CREAM_DARK);
  }
  boxAt(x, y, z + 5, w, 3, 3, CREAM_DARK);
}

void drawDoor(
  float x, float y, float z,
  float w, float h, int doorColor
) {
  boxAt(x, y, z, w, h, 6, doorColor);

  boxAt(x, y - h / 2, z + 4, w + 8, 5, 8, CREAM_LIGHT);
  boxAt(x - w / 2, y, z + 4, 5, h + 6, 8, CREAM_LIGHT);
  boxAt(x + w / 2, y, z + 4, 5, h + 6, 8, CREAM_LIGHT);

  boxAt(x, y - h * 0.20, z + 4, w * 0.65, h * 0.34, 3, TEAL_LIGHT);
  boxAt(x, y + h * 0.22, z + 4, w * 0.65, h * 0.34, 3, TEAL);

  boxAt(x + w * 0.28, y, z + 7, 3, 8, 3, GOLD);
}

void drawChamferedBalcony() {
  boxAt(150, -131, 136, 390, 8, 44, CREAM_DARK);
  boxAt(176.5, -131, 184, 337, 8, 52, CREAM_DARK);

  fill(CREAM_DARK);
  noStroke();
  beginShape(TRIANGLES);
  normal(0, -1, 0);
  vertex(-45, -135, 158);
  vertex(  8, -135, 158);
  vertex(  8, -135, 210);

  normal(0, 1, 0);
  vertex(-45, -127, 158);
  vertex(  8, -127, 210);
  vertex(  8, -127, 158);
  endShape();

  drawWallSegment(-45, 158, 8, 210, -127, -135, 6, CREAM_LIGHT);

  drawWallSegment(8, 210, 345, 210, -127, -132, 6, TEAL);
  drawWallSegment(-45, 158, 8, 210, -127, -132, 7, TEAL);

  drawWallSegment(-45, 115, -45, 158, -135, -192, 14, CREAM);
  drawWallSegment(-45, 158,   8, 210, -135, -192, 14, CREAM);
  drawWallSegment(  8, 210, 345, 210, -135, -192, 14, CREAM);
  drawWallSegment(345, 210, 345, 115, -135, -192, 14, CREAM);

  drawWallSegment(-45, 115, -45, 158, -191, -196, 18, CREAM_LIGHT);
  drawWallSegment(-45, 158,   8, 210, -191, -196, 18, CREAM_LIGHT);
  drawWallSegment(  8, 210, 345, 210, -191, -196, 18, CREAM_LIGHT);
  drawWallSegment(345, 210, 345, 115, -191, -196, 18, CREAM_LIGHT);

  drawWallSegment(8, 211, 345, 211, -187, -191, 16, TEAL);
  drawWallSegment(-45, 159, 8, 211, -187, -191, 16, TEAL);

  drawPeakedDiamond( 72, -164, 212, 27, CREAM_LIGHT, TEAL_DARK, false);
  drawPeakedDiamond(178, -164, 212, 27, CREAM_LIGHT, TEAL_DARK, false);
  drawPeakedDiamond(284, -164, 212, 27, CREAM_LIGHT, TEAL_DARK, false);

  float chamferAngle = -atan2(52, 53);
  pushMatrix();
  translate(-18.5, -164, 184);
  rotateY(chamferAngle);
  drawPeakedDiamond(0, 0, 5, 21, CREAM_LIGHT, TEAL_DARK, false);
  popMatrix();
}

void drawPeakedDiamond(
  float x, float y, float z,
  float s, int borderColor, int insideColor, boolean glowing
) {
  pushMatrix();
  translate(x, y, z);

  noStroke();
  fill(TEAL_DARK);
  beginShape(TRIANGLES);
  vertex(-s * 0.88, -s * 0.12, -2);
  vertex(0, -s * 1.32, -2);
  vertex(s * 0.88, -s * 0.12, -2);
  endShape();

  fill(borderColor);
  beginShape();
  vertex(0, -s * 1.15, 0);
  vertex(s * 0.85, 0, 0);
  vertex(0, s * 1.05, 0);
  vertex(-s * 0.85, 0, 0);
  endShape(CLOSE);

  int inner = (glowing && nightMode) ? 0xFFFFD87D : insideColor;
  fill(inner);
  beginShape();
  vertex(0, -s * 0.82, 2);
  vertex(s * 0.62, 0, 2);
  vertex(0, s * 0.82, 2);
  vertex(-s * 0.62, 0, 2);
  endShape(CLOSE);

  noLights();
  stroke(borderColor);
  strokeWeight(3.2);
  noFill();
  beginShape();
  vertex(0, -s * 0.82, 4);
  vertex(s * 0.62, 0, 4);
  vertex(0, s * 0.82, 4);
  vertex(-s * 0.62, 0, 4);
  endShape(CLOSE);

  line(-s * 0.31, -s * 0.41, 4,  s * 0.31,  s * 0.41, 4);
  line(-s * 0.31,  s * 0.41, 4,  s * 0.31, -s * 0.41, 4);
  line(-s * 0.15, -s * 0.61, 4,  s * 0.46,  s * 0.20, 4);
  line(-s * 0.46, -s * 0.20, 4,  s * 0.15,  s * 0.61, 4);
  line(-s * 0.46,  s * 0.20, 4,  s * 0.15, -s * 0.61, 4);
  line(-s * 0.15,  s * 0.61, 4,  s * 0.46, -s * 0.20, 4);

  noStroke();
  applySceneLights();
  popMatrix();
}

void drawRoofDetails() {
  boxAt(165, -296, -10, 396, 10, 296, CREAM_LIGHT);
  boxAt(165, -289, -10, 392, 5, 292, TEAL_DARK);
  boxAt(342, -215, 45, 5, 160, 150, CREAM_LIGHT);
}

void drawRearAndSideDetails() {
  float towerMidZ = (79.0 + towerRearZ) * 0.5;

  pushMatrix();
  translate(-351, -68, towerMidZ - 15);
  rotateY(-HALF_PI);
  drawWindow(0, 0, 0, 52, 58, GLASS, false);
  popMatrix();

  pushMatrix();
  translate(342, -68, -55);
  rotateY(HALF_PI);
  drawWindow(0, 0, 0, 52, 62, GLASS, false);
  popMatrix();

  pushMatrix();
  translate(342, -215, -55);
  rotateY(HALF_PI);
  drawWindow(0, 0, 0, 52, 62, GLASS, false);
  popMatrix();

  boxAt(250, -215, -155, 160, 158, 6, TEAL);
  boxAt(250, -68, -161, 160, 136, 6, TEAL);

  pushMatrix();
  translate(115, -64, -161);
  rotateY(PI);
  drawDoor(0, 0, 0, 48, 92, TEAL_DARK);
  popMatrix();
  boxAt(115, -15, -166, 62, 6, 14, CREAM_LIGHT);
  boxAt(115, -9,  -173, 70, 6, 28, CREAM_DARK);
  boxAt(115, -3,  -180, 78, 6, 42, CREAM_LIGHT);

  pushMatrix();
  translate(15, -66, -161);
  rotateY(PI);
  drawWindow(0, 0, 0, 52, 60, GLASS_GREEN, false);
  popMatrix();

  pushMatrix();
  translate(255, -66, -166);
  rotateY(PI);
  drawWindow(0, 0, 0, 54, 60, GLASS, true);
  popMatrix();

  pushMatrix();
  translate(55, -215, -156);
  rotateY(PI);
  drawWindow(0, 0, 0, 48, 62, GLASS_GREEN, false);
  popMatrix();

  pushMatrix();
  translate(245, -215, -160);
  rotateY(PI);
  drawWindow(0, 0, 0, 52, 64, GLASS, false);
  popMatrix();

  boxAt(-140, -174, -142, 210, 38, 8, CREAM);
  boxAt(-140, -195, -142, 214, 5, 12, CREAM_LIGHT);

  boxAt(-52, -225, -162, 34, 24, 14, CREAM_LIGHT);
  boxAt(-58, -225, -170, 16, 16, 3, ROOF);

  pushMatrix();
  translate(-300, -195, towerRearZ - 2);
  rotateY(PI);
  drawWindow(0, 0, 0, 34, 42, GLASS_GREEN, false);
  popMatrix();
}

// ============================================================
// CURVED COMPOUND WALLS, PILLARS & GATES
// ============================================================

void drawCompoundWalls() {
  float midPillarX = (leftWallStartX - 65.0) * 0.5;
  drawCurvedWall(leftWallStartX, midPillarX, 285, 0, 62, 18);
  boxAt(midPillarX, -36, 285, 16, 72, 20, CREAM_LIGHT);
  drawCurvedWall(midPillarX, -65, 285, 0, 62, 18);

  drawCurvedWall(-15, 60, 285, 0, 62, 11);
  boxAt(22, -46, 296, 10, 12, 6, BLACK);

  drawCurvedWall(195, 480, 285, 0, 62, 18);
}

void drawCurvedWall(
  float x1, float x2, float z,
  float bottomY, float h, float arch
) {
  int steps = 24;
  noStroke();
  fill(CREAM);

  beginShape(QUAD_STRIP);
  normal(0, 0, 1);
  for (int i = 0; i <= steps; i++) {
    float t = i / (float)steps;
    float x = lerp(x1, x2, t);
    float top = bottomY - h - sin(t * PI) * arch;
    vertex(x, bottomY, z + 7);
    vertex(x, top, z + 7);
  }
  endShape();

  beginShape(QUAD_STRIP);
  normal(0, 0, -1);
  for (int i = 0; i <= steps; i++) {
    float t = i / (float)steps;
    float x = lerp(x1, x2, t);
    float top = bottomY - h - sin(t * PI) * arch;
    vertex(x, top, z - 7);
    vertex(x, bottomY, z - 7);
  }
  endShape();

  noLights();
  stroke(CREAM_LIGHT);
  strokeWeight(5);
  noFill();
  beginShape();
  for (int i = 0; i <= steps; i++) {
    float t = i / (float)steps;
    float x = lerp(x1, x2, t);
    float top = bottomY - h - sin(t * PI) * arch;
    vertex(x, top, z);
  }
  endShape();

  stroke(TEAL);
  strokeWeight(3);
  beginShape();
  for (int i = 0; i <= steps; i++) {
    float t = i / (float)steps;
    float x = lerp(x1, x2, t);
    float top = bottomY - h - sin(t * PI) * arch;
    vertex(x, top + 3, z + 8);
  }
  endShape();
  noStroke();
  applySceneLights();
}

void drawEntrancePillars() {
  drawPillar(leftWallStartX);
  drawPillar(-65);
  drawPillar(-15);
  drawPillar(60);
  drawPillar(195);
}

void drawPillar(float x) {
  boxAt(x, -36, 285, 22, 72, 26, CREAM);
  boxAt(x, -74, 285, 30, 7, 32, CREAM_LIGHT);
  boxAt(x, -2, 285, 28, 6, 30, CREAM_DARK);
  boxAt(x, -36, 299, 10, 28, 3, TEAL);
}

void drawGates() {
  drawGate(-40, -37, 286, 38, 72, true);
  drawGate(127.5, -38, 286, 112, 74, false);
}

void drawGate(
  float x, float y, float z,
  float w, float h, boolean pedestrian
) {
  pushMatrix();
  translate(x, y, z);

  noStroke();
  fill(BLACK);
  box(w, h, 5);

  float panelW = pedestrian ? w * 0.28 : w * 0.30;
  boxAt(-w * 0.24, h * 0.08, 3, panelW, h * 0.44, 3, RED);
  boxAt( w * 0.24, h * 0.08, 3, panelW, h * 0.44, 3, GREEN);
  boxAt(-w * 0.24, -h * 0.20, 4, panelW * 0.7, h * 0.16, 2, BLUE);
  boxAt( w * 0.24, -h * 0.20, 4, panelW * 0.7, h * 0.16, 2, GREEN_LIGHT);

  for (int i = 0; i < 4; i++) {
    float by = -h * 0.38 + i * h * 0.24;
    boxAt(0, by, 5, w - 4, 3, 3, BLACK);
  }
  for (float bx = -w * 0.42; bx <= w * 0.42; bx += 9) {
    boxAt(bx, 0, 6, 2.5, h - 4, 2.5, BLACK);
  }

  for (float bx = -w * 0.36; bx <= w * 0.36; bx += 16) {
    boxAt(bx, -h * 0.38, 7, 4, 4, 2, GOLD);
    boxAt(bx, -h * 0.14, 7, 4, 4, 2, GOLD);
  }

  pushMatrix();
  translate(0, h * 0.26, 7);
  fill(GOLD);
  sphereDetail(8);
  sphere(pedestrian ? 4.5 : 7);
  popMatrix();

  noLights();
  stroke(BLACK);
  strokeWeight(3);
  noFill();
  beginShape();
  for (int i = 0; i <= 12; i++) {
    float t = i / 12.0;
    float gx = lerp(-w * 0.48, w * 0.48, t);
    float gy = -h * 0.48 - sin(t * PI) * 8;
    vertex(gx, gy, 5);
  }
  endShape();
  noStroke();
  applySceneLights();

  for (float bx = -w * 0.40; bx <= w * 0.40; bx += 18) {
    boxAt(bx, -h * 0.54, 5, 3, 5, 3, GOLD);
  }

  popMatrix();
}

// ============================================================
// BATCHED GARDEN, SHRUBS & PALM TREES
// ============================================================

void rebuildGardenAndPalms() {
  PShape sMesh = createShape();
  sMesh.beginShape(TRIANGLES);
  sMesh.noStroke();

  int idx = 0;
  for (float x = leftWallStartX + 25; x <= -85; x += 44) {
    appendShrub(sMesh, x, 0, 260, 0.85 + (idx % 3) * 0.12);
    appendFlower(sMesh, x - 10, -14, 268, idx);
    appendFlower(sMesh, x + 12, -10, 266, idx + 1);
    idx++;
  }

  for (int i = 0; i < 6; i++) {
    float x = 225 + i * 45;
    appendShrub(sMesh, x, 0, 260, 0.90 + (i % 2) * 0.15);
    appendFlower(sMesh, x, -12, 268, i + 2);
  }

  appendShrub(sMesh, -220, 0, min(-230, towerRearZ - 45), 1.0);
  appendShrub(sMesh, 330, 0, -210, 1.1);

  appendPalmTrunk(sMesh, -380, 0, min(-245, towerRearZ - 60), 360);
  appendPalmTrunk(sMesh, -40,  0, -240, 385);
  appendPalmTrunk(sMesh, 455,  0, -60,  345);

  sMesh.endShape();

  PShape sLines = createShape();
  sLines.beginShape(LINES);
  sLines.stroke(LEAF_DARK);
  sLines.strokeWeight(4.2);

  appendPalmFronds(sLines, -380, 0, min(-245, towerRearZ - 60), 360);
  appendPalmFronds(sLines, -40,  0, -240, 385);
  appendPalmFronds(sLines, 455,  0, -60,  345);

  sLines.endShape();

  gardenAndPalmsMeshShape = sMesh;
  gardenAndPalmsLinesShape = sLines;
}

void appendShrub(PShape s, float x, float y, float z, float sc) {
  addSphereToShape(s, x,           y - 12 * sc, z, 16 * sc, 8, 6, LEAF_DARK);
  addSphereToShape(s, x + 14 * sc, y - 17 * sc, z, 14 * sc, 8, 6, LEAF);
  addSphereToShape(s, x - 11 * sc, y - 21 * sc, z, 11 * sc, 8, 6, LEAF_LIGHT);
}

void appendFlower(PShape s, float x, float y, float z, int index) {
  int petal = (index % 3 == 0) ? 0xFFFF6CA8 : (index % 3 == 1 ? 0xFFFFD66D : 0xFFE790E7);
  addSphereToShape(s, x, y, z, 4.0, 6, 4, petal);
  addSphereToShape(s, x, y - 1.5, z + 1.5, 2.0, 6, 4, GOLD);
}

void appendPalmTrunk(PShape s, float x, float y, float z, float h) {
  int segs = 10;
  int sides = 8;
  for (int is = 0; is < segs; is++) {
    float t0 = is / (float)segs;
    float t1 = (is + 1) / (float)segs;
    float x0 = x + t0 * 18.0, y0 = y - t0 * h;
    float x1 = x + t1 * 18.0, y1 = y - t1 * h;
    float r0 = lerp(6.0, 3.2, t0);
    float r1 = lerp(6.0, 3.2, t1);
    int col = (is % 2 == 0) ? 0xFF60442A : 0xFF523820;

    for (int k = 0; k < sides; k++) {
      float a0 = (k / (float)sides) * TWO_PI;
      float a1 = ((k + 1) / (float)sides) * TWO_PI;
      float c0 = cos(a0), s0 = sin(a0);
      float c1 = cos(a1), s1 = sin(a1);
      addLitTri(s, x0 + c0 * r0, y0, z + s0 * r0, col, x0 + c1 * r0, y0, z + s1 * r0, col, x1 + c1 * r1, y1, z + s1 * r1, col);
      addLitTri(s, x0 + c0 * r0, y0, z + s0 * r0, col, x1 + c1 * r1, y1, z + s1 * r1, col, x1 + c0 * r1, y1, z + s0 * r1, col);
    }
  }
}

void appendPalmFronds(PShape sLines, float x, float y, float z, float h) {
  float tx = x + 18;
  float ty = y - h;

  for (int i = 0; i < 11; i++) {
    float a = PI + i * PI / 10.0;
    float ex = tx + cos(a) * 140;
    float ey = ty + sin(a) * 82;
    sLines.vertex(tx, ty, z);
    sLines.vertex(ex, ey, z);
    for (int k = 1; k <= 5; k++) {
      float t = k / 6.0;
      float mx = lerp(tx, ex, t);
      float my = lerp(ty, ey, t);
      sLines.vertex(mx, my, z);
      sLines.vertex(mx + 16, my + 12, z + 3);
      sLines.vertex(mx, my, z);
      sLines.vertex(mx - 16, my + 12, z - 3);
    }
  }
}

// ============================================================
// NEATLY ALIGNED KARTHIGAI DEEPAM LAMP POSITIONS & BATCHED BOWL
// ============================================================

PShape buildLampBowlShape() {
  PShape s = createShape();
  s.beginShape(TRIANGLES);
  s.noStroke();

  int segs = 16;
  float[] rx = {7.5, 5.0, 2.0};
  float[] rz = {5.0, 3.0, 1.25};
  float[] yy = {-2.0, -2.3, -2.6};
  int[] cols = {0xFF9B4F2E, 0xFFD87D40, GOLD_DARK};

  for (int layer = 0; layer < 3; layer++) {
    for (int i = 0; i < segs; i++) {
      float a0 = (i / (float)segs) * TWO_PI;
      float a1 = ((i + 1) / (float)segs) * TWO_PI;
      addLitTri(
        s,
        0, yy[layer], 0, cols[layer],
        cos(a1) * rx[layer], yy[layer], sin(a1) * rz[layer], cols[layer],
        cos(a0) * rx[layer], yy[layer], sin(a0) * rz[layer], cols[layer]
      );
    }
  }

  s.endShape();
  return s;
}

void createLamps() {
  lamps.clear();

  for (float x = -345; x <= -255; x += 22) {
    addLamp(x, -277, 82, 0);
  }
  for (float x = -235; x <= 50; x += 24) {
    addLamp(x, -276, 87, 0);
  }
  for (float x = -25; x <= 355; x += 24) {
    addLamp(x, -301, 134, 0);
  }
  for (float z = -140; z <= 120; z += 26) {
    addLamp(-28, -301, z, 0);
  }
  for (float x = 140; x <= 335; x += 24) {
    addLamp(x, -372, 125, 0);
  }
  for (float z = -125; z <= 115; z += 26) {
    addLamp(136, -372, z, 0);
  }

  for (float x = 14; x <= 340; x += 22) {
    if (abs(x - 72) < 12 || abs(x - 178) < 12 || abs(x - 284) < 12) continue;
    addLamp(x, -196, 212, 1);
  }
  for (int i = 0; i <= 3; i++) {
    float t = i / 3.0;
    addLamp(lerp(-42, 6, t), -196, lerp(160, 208, t), 1);
  }
  for (float x = 12; x <= 342; x += 22) {
    addLamp(x, -135, 214, 1);
  }
  for (int i = 0; i <= 3; i++) {
    float t = i / 3.0;
    addLamp(lerp(-44, 6, t), -135, lerp(160, 210, t), 1);
  }
  for (float x = -245; x <= -160; x += 21) {
    addLamp(x, -186.5, 100, 1);
  }
  for (int i = 1; i <= 8; i++) {
    float t = i / 8.5;
    addLamp(lerp(-155, -20, t), lerp(-186, -12, t), 100, 1);
  }

  float midPillarX = (leftWallStartX - 65.0) * 0.5;
  for (float x = leftWallStartX + 12; x <= midPillarX - 12; x += 23) {
    float t = map(x, leftWallStartX, midPillarX, 0, 1);
    addLamp(x, -64 - sin(t * PI) * 18, 285, 2);
  }
  for (float x = midPillarX + 12; x <= -78; x += 23) {
    float t = map(x, midPillarX, -65, 0, 1);
    addLamp(x, -64 - sin(t * PI) * 18, 285, 2);
  }
  for (float x = -4; x <= 48; x += 18) {
    float t = map(x, -15, 60, 0, 1);
    addLamp(x, -64 - sin(t * PI) * 11, 285, 2);
  }
  for (float x = 208; x <= 470; x += 23) {
    float t = map(x, 195, 480, 0, 1);
    addLamp(x, -64 - sin(t * PI) * 18, 285, 2);
  }
  addLamp(leftWallStartX, -78, 285, 2);
  addLamp(-65, -78, 285, 2);
  addLamp(-15, -78, 285, 2);
  addLamp(60,  -78, 285, 2);
  addLamp(195, -78, 285, 2);

  for (float x = leftWallStartX + 20; x <= -75; x += 46) {
    addLamp(x, 0, 322, 3);
  }
  for (float x = 205; x <= 455; x += 46) {
    addLamp(x, 0, 322, 3);
  }
  float kx = 128;
  float kz = 365;
  for (float a = 0; a < TWO_PI; a += PI / 6.0) {
    addLamp(kx + cos(a) * 62, 0, kz + sin(a) * 38, 3);
  }
  for (float a = 0; a < TWO_PI; a += PI / 4.0) {
    addLamp(kx + cos(a) * 34, 0, kz + sin(a) * 21, 3);
  }
  addLamp(kx, 0, kz, 3);

  for (float x = -80; x <= 290; x += 46) {
    addLamp(x, -2, -250, 3);
  }
}

void addLamp(float x, float y, float z, int zone) {
  lamps.add(new Lamp(x, y, z, zone));
}

// ============================================================
// DRAW LAMPS WITH WIND + DRONE DOWNWASH FLAME LEAN
// ============================================================

void drawLamps() {
  int step = max(1, round(1.0 / max(0.10, lampDensity)));
  float t = frameNumber * 0.04 * max(0.2, airflowSpeed);

  noLights();
  for (int i = 0; i < lamps.size(); i += step) {
    Lamp l = lamps.get(i);
    if (!zones[l.zone]) continue;

    computeAirVelocity(l.x, l.y - 10, l.z, t);
    float windScale = (l.zone == 1 && l.y > -140) ? 0.45 : 1.0;
    float windLeanX = airVec.x * airflowSpeed * 1.45 * windScale;
    float windLeanZ = airVec.z * airflowSpeed * 1.15 * windScale;

    float flicker = 1.0 + sin(frameNumber * flameSpeed + l.phase) * 0.14;

    pushMatrix();
    translate(l.x, l.y, l.z);
    scale(l.size);
    shape(lampBowlShape);
    if (lampBrightness > 0.02) {
      drawFlame(lampBrightness * flicker, l.phase, windLeanX, windLeanZ);
    }
    popMatrix();
  }
  applySceneLights();
}

void drawFlame(float power, float phase, float windLeanX, float windLeanZ) {
  float s = constrain(power, 0.2, 1.5);
  float flutter = sin(frameNumber * flameSpeed + phase) * 1.4;
  float lx = constrain(windLeanX + flutter, -5.5, 5.5);
  float lz = constrain(windLeanZ, -4.0, 4.0);

  pushMatrix();
  translate(lx * 0.5, -7, lz * 0.5);

  noStroke();
  fill(255, 80, 12, 225);
  triangle(-3.6 * s, 2, 3.6 * s, 2, lx, -14 * s);

  fill(255, 168, 28, 245);
  triangle(-2.3 * s, 1, 2.3 * s, 1, lx * 0.75, -10 * s);

  fill(255, 240, 175, 255);
  ellipse(lx * 0.2, -3, 2.3 * s, 3.8 * s);

  popMatrix();
}

// ============================================================
// 3D AIRFLOW VECTOR FIELD SIMULATION
// ============================================================

void createAirTracers() {
  tracers.clear();
  for (int i = 0; i < 32; i++) {
    tracers.add(new AirTracer());
  }
}

void computeAirVelocity(float x, float y, float z, float t) {
  float vx = 1.00 + 0.14 * sin(t * 0.7 + z * 0.005);
  float vy = 0.04 * sin(t * 0.9 + x * 0.006);
  float vz = -0.45 + 0.10 * cos(t * 0.6 + x * 0.004);

  deflectAroundBody(x, y, z, 145, -170, 10, 220, 210, 185, 1.0, vx, vy, vz);
  vx = airVec.x; vy = airVec.y; vz = airVec.z;

  float towerMidZ = (79.0 + towerRearZ) * 0.5;
  float towerRadZ = max(130.0, (79.0 - towerRearZ) * 0.65);
  deflectAroundBody(x, y, z, -200, -145, towerMidZ, 165, 155, towerRadZ, 0.92, vx, vy, vz);
  vx = airVec.x; vy = airVec.y; vz = airVec.z;

  if (droneCount > 0 && droneSpeed > 0.1) {
    float fwdOffset = (droneOrbitRadius + 8.5) * vimanaScale * droneAlignBlend;
    float centerX = vimanaX + cos(vimanaHeading) * fwdOffset;
    float centerZ = vimanaZ - sin(vimanaHeading) * fwdOffset;

    float dxV = x - centerX;
    float dzV = z - centerZ;
    float rHoriz = sqrt(dxV * dxV + dzV * dzV);
    float ringRad = lerp(droneOrbitRadius * vimanaScale, 0.0, droneAlignBlend);
    float dronePlaneY = vimanaY + lerp(3.4, -2.5, droneAlignBlend) * vimanaScale;
    float dyBelow = y - dronePlaneY;
    float outerBound = lerp(ringRad * 1.45, 16.0 * vimanaScale, droneAlignBlend);

    if (rHoriz < outerBound && dyBelow > -110.0 && dyBelow < 420.0) {
      float ringDist = (rHoriz - ringRad) / (9.0 * vimanaScale);
      float ringEnv = exp(-ringDist * ringDist * 1.2);
      float vertEnv = exp(-max(0.0, dyBelow) / 260.0);
      float fleetScale = min(1.8, droneCount / 6.0);
      float droneFactor = (droneSpeed / 14.0) * fleetScale * ringEnv * vertEnv;

      vy += 0.85 * droneFactor;
      if (rHoriz > 1.0 && droneAlignBlend < 0.95) {
        float swirl = (1.0 - droneAlignBlend);
        vx += -(dzV / rHoriz) * 0.42 * droneFactor * swirl;
        vz +=  (dxV / rHoriz) * 0.42 * droneFactor * swirl;
      }
    }
  }

  if (abs(z - 285) < 85 && y > -120 && x > leftWallStartX && x < 480) {
    float dz = (z - 285) / 52.0;
    float wallW = exp(-dz * dz) * max(0.0, 1.0 - abs(y) / 120.0);
    vy -= 0.55 * wallW;
    vz *= (1.0 - 0.30 * wallW);
  }

  if (x > -340 && x < 340 && y > -385 && y < -30 && z > towerRearZ && z < 230) {
    vy -= 0.11;
  }

  if (y > -32 && vy > 0) {
    vy = -0.06;
  }

  airVec.set(vx, vy, vz);
}

void deflectAroundBody(
  float x, float y, float z,
  float cx, float cy, float cz,
  float rx, float ry, float rz,
  float strength,
  float vx, float vy, float vz
) {
  float dx = (x - cx) / rx;
  float dy = (y - cy) / ry;
  float dz = (z - cz) / rz;
  float r = sqrt(max(0.05, dx * dx + dy * dy + dz * dz));

  if (r < 2.3) {
    float w = strength * exp(-1.15 * max(0.0, r - 0.85));
    float nx = dx / r;
    float ny = dy / r;
    float nz = dz / r;
    float dot = vx * nx + vy * ny + vz * nz;
    if (dot < 0) {
      vx -= (1.15 * w) * dot * nx;
      vy -= (1.15 * w) * dot * ny;
      vz -= (1.15 * w) * dot * nz;
    }
    float speedup = 0.24 * w * (1.0 - abs(dot));
    vx += speedup * 1.0;
    vz += speedup * -0.45;
  }
  airVec.set(vx, vy, vz);
}

boolean insideHouseCore(float x, float y, float z) {
  boolean inRightWing      = (x > -35  && x < 340 && y > -295 && y < -5 && z > -155 && z < 130);
  boolean inWestGroundRoom = (x > -251 && x < -35 && y > -146 && y < -5 && z > -150 && z < 74);
  boolean inTower          = (x > -350 && x < -248 && y > -272 && y < -5 && z > towerRearZ && z < 82);
  return inRightWing || inWestGroundRoom || inTower;
}

void drawAirflowField() {
  float t = frameNumber * 0.045 * max(0.1, airflowSpeed);

  for (float x = -440; x <= 440; x += 110) {
    for (float y = -580; y <= -50; y += 115) {
      for (float z = -260; z <= 360; z += 155) {
        if (insideHouseCore(x, y, z)) continue;

        computeAirVelocity(x, y, z, t);
        float mag = airVec.mag();
        if (mag < 0.05) continue;

        float arrowLen = constrain(24 + mag * 18 * (0.4 + airflowSpeed * 0.6), 16, 62);
        dirVec.set(airVec.x / mag, airVec.y / mag, airVec.z / mag);

        float ex = x + dirVec.x * arrowLen;
        float ey = y + dirVec.y * arrowLen;
        float ez = z + dirVec.z * arrowLen;

        float spdNorm = constrain((mag - 0.65) / 0.85, 0, 1);
        int col = lerpColor(0xFF34B8FF, 0xFF8CFFDF, spdNorm);
        if (spdNorm > 0.72) {
          col = lerpColor(0xFF8CFFDF, GOLD, (spdNorm - 0.72) / 0.28);
        }

        stroke(red(col), green(col), blue(col), 195);
        strokeWeight(1.9);
        line(x, y, z, ex, ey, ez);

        if (abs(dirVec.y) > 0.92) {
          upRef.set(1, 0, 0);
        } else {
          upRef.set(0, 1, 0);
        }
        PVector.cross(dirVec, upRef, side1);
        side1.normalize();
        PVector.cross(dirVec, side1, side2);
        side2.normalize();

        float headLen = 8.5;
        float headR = 3.8;
        float bx = ex - dirVec.x * headLen;
        float by = ey - dirVec.y * headLen;
        float bz = ez - dirVec.z * headLen;

        line(ex, ey, ez, bx + side1.x * headR, by + side1.y * headR, bz + side1.z * headR);
        line(ex, ey, ez, bx - side1.x * headR, by - side1.y * headR, bz - side1.z * headR);
        line(ex, ey, ez, bx + side2.x * headR, by + side2.y * headR, bz + side2.z * headR);
        line(ex, ey, ez, bx - side2.x * headR, by - side2.y * headR, bz - side2.z * headR);
      }
    }
  }

  float dt = 5.5 * airflowSpeed;
  for (int i = 0; i < tracers.size(); i++) {
    AirTracer tr = tracers.get(i);
    tr.px = tr.x;
    tr.py = tr.y;
    tr.pz = tr.z;

    if (airflowSpeed > 0.01) {
      computeAirVelocity(tr.x, tr.y, tr.z, t);
      tr.x += airVec.x * dt;
      tr.y += airVec.y * dt;
      tr.z += airVec.z * dt;
      tr.life -= 0.008 * max(0.4, airflowSpeed);
    }

    if (tr.x > 510 || tr.z < -340 || tr.y < -740 || tr.y > -5 || tr.life <= 0 || insideHouseCore(tr.x, tr.y, tr.z)) {
      tr.respawn(false);
    }

    stroke(150, 240, 255, 185 * tr.life);
    strokeWeight(2.4);
    line(tr.px, tr.py, tr.pz, tr.x, tr.y, tr.z);
  }

  noStroke();
}

// ============================================================
// SMALL FLIGHT-PLANE SCRIBBLE CANVAS (BOTTOM-RIGHT OVERLAY)
// ============================================================

float scribblePadW() {
  return min(216, width * 0.36);
}

float scribblePadH() {
  return showScribblePad ? min(206, height * 0.34) : 28;
}

float scribblePadX() {
  return width - scribblePadW() - 12;
}

float scribblePadY() {
  return height - scribblePadH() - 12;
}

float scribblePlotX() { return scribblePadX() + 10; }
float scribblePlotY() { return scribblePadY() + 28; }
float scribblePlotW() { return scribblePadW() - 20; }
float scribblePlotH() { return scribblePadH() - 56; }

float worldToPadX(float wx) {
  float u = constrain((wx - PLANE_MIN_X) / (PLANE_MAX_X - PLANE_MIN_X), 0, 1);
  return scribblePlotX() + u * scribblePlotW();
}

float worldToPadY(float wz) {
  float v = constrain((wz - PLANE_MIN_Z) / (PLANE_MAX_Z - PLANE_MIN_Z), 0, 1);
  return scribblePlotY() + v * scribblePlotH();
}

float padToWorldX(float px) {
  float u = constrain((px - scribblePlotX()) / scribblePlotW(), 0, 1);
  return lerp(PLANE_MIN_X, PLANE_MAX_X, u);
}

float padToWorldZ(float py) {
  float v = constrain((py - scribblePlotY()) / scribblePlotH(), 0, 1);
  return lerp(PLANE_MIN_Z, PLANE_MAX_Z, v);
}

void drawScribblePad() {
  float px = scribblePadX();
  float py = scribblePadY();
  float pw = scribblePadW();
  float ph = scribblePadH();

  noStroke();
  fill(12, 22, 36, 236);
  rect(px, py, pw, ph, 11);

  stroke(GOLD);
  strokeWeight(1.4);
  noFill();
  rect(px, py, pw, ph, 11);
  noStroke();

  fill(255, 221, 157);
  textAlign(LEFT, TOP);
  textSize(9.5);
  text("3D FLIGHT RADAR / PAD", px + 10, py + 8);

  fill(35, 50, 68);
  stroke(130, 155, 175);
  strokeWeight(1);
  rect(px + pw - 28, py + 6, 18, 16, 4);
  noStroke();
  fill(WHITE);
  textAlign(CENTER, CENTER);
  textSize(10);
  text(showScribblePad ? "-" : "+", px + pw - 19, py + 14);

  if (!showScribblePad) return;

  float gx = scribblePlotX();
  float gy = scribblePlotY();
  float gw = scribblePlotW();
  float gh = scribblePlotH();

  fill(18, 34, 54, 245);
  stroke(95, 135, 165);
  strokeWeight(1.1);
  rect(gx, gy, gw, gh, 6);

  stroke(75, 110, 140, 80);
  strokeWeight(0.8);
  for (int i = 1; i < 4; i++) {
    float lx = gx + (gw * i) / 4.0;
    float ly = gy + (gh * i) / 4.0;
    line(lx, gy, lx, gy + gh);
    line(gx, ly, gx + gw, ly);
  }

  noStroke();
  fill(215, 198, 174, 70);
  float hx0 = worldToPadX(-40);
  float hz0 = worldToPadY(-159);
  float hx1 = worldToPadX(340);
  float hz1 = worldToPadY(117);
  rect(hx0, hz0, hx1 - hx0, hz1 - hz0);

  // Enclosed west ground room footprint on radar
  float wx0 = worldToPadX(-250);
  float wz0 = worldToPadY(-150);
  float wx1 = worldToPadX(-40);
  float wz1 = worldToPadY(35);
  rect(wx0, wz0, wx1 - wx0, wz1 - wz0);

  float tx0 = worldToPadX(-350);
  float tz0 = worldToPadY(towerRearZ);
  float tx1 = worldToPadX(-250);
  float tz1 = worldToPadY(79);
  rect(tx0, tz0, tx1 - tx0, tz1 - tz0);

  stroke(255, 220, 150, 85);
  strokeWeight(1.3);
  float wz = worldToPadY(285);
  line(worldToPadX(leftWallStartX), wz, worldToPadX(480), wz);

  // Altitude-tinted 2D projection of the active 3D trajectory
  if (flightPath.size() >= 2) {
    strokeWeight(1.8);
    float altSpan = max(12.0, curveHeight * 0.65);
    for (int i = 0; i < flightPath.size() - 1; i++) {
      PVector a = flightPath.get(i);
      PVector b = flightPath.get(i + 1);
      float hNorm = constrain((-a.y + altSpan) / (2.0 * altSpan), 0.0, 1.0);
      int segCol = lerpColor(0xFFFF8C42, 0xFF66F7FF, hNorm);
      stroke(segCol, 225);
      line(worldToPadX(a.x), worldToPadY(a.z), worldToPadX(b.x), worldToPadY(b.z));
    }
    if (scribbleClosedLoop) {
      PVector a = flightPath.get(flightPath.size() - 1);
      PVector b = flightPath.get(0);
      stroke(255, 204, 88, 220);
      line(worldToPadX(a.x), worldToPadY(a.z), worldToPadX(b.x), worldToPadY(b.z));
    }

    PVector s0 = flightPath.get(0);
    noStroke();
    fill(120, 250, 220);
    ellipse(worldToPadX(s0.x), worldToPadY(s0.z), 4.5, 4.5);
  }

  if (scribbleDrawing && rawScribblePoints.size() >= 2) {
    stroke(125, 245, 255);
    strokeWeight(2.2);
    noFill();
    beginShape();
    for (int i = 0; i < rawScribblePoints.size(); i++) {
      PVector p = rawScribblePoints.get(i);
      vertex(worldToPadX(p.x), worldToPadY(p.z));
    }
    endShape();
  }

  float vxPad = worldToPadX(vimanaX);
  float vzPad = worldToPadY(vimanaZ);
  float dirX  = cos(vimanaHeading);
  float dirZ  = -sin(vimanaHeading);

  stroke(130, 245, 255);
  strokeWeight(1.6);
  line(vxPad, vzPad, vxPad + dirX * 10.0, vzPad + dirZ * 10.0);

  noStroke();
  fill(GOLD_BRIGHT);
  ellipse(vxPad, vzPad, 7.5, 7.5);
  fill(RED_LIGHT);
  ellipse(vxPad, vzPad, 3.2, 3.2);

  fill(175, 225, 245, 215);
  textAlign(LEFT, TOP);
  textSize(7.8);
  String modeLabel = hasCustomScribble ? "CUSTOM 3D SCRIBBLE" : CURVE_NAMES[activeCurveType];
  text(modeLabel, gx + 4, gy + 3);

  float btnY = gy + gh + 5;
  float btnH = 18;
  float btnW = (gw - 8) / 3.0;

  fill(56, 68, 84);
  stroke(140, 165, 185);
  strokeWeight(1);
  rect(gx, btnY, btnW, btnH, 4);
  noStroke();
  fill(WHITE);
  textAlign(CENTER, CENTER);
  textSize(8);
  text("RESET", gx + btnW * 0.5, btnY + btnH * 0.5);

  fill(42, 76, 92);
  stroke(140, 185, 205);
  strokeWeight(1);
  rect(gx + btnW + 4, btnY, btnW, btnH, 4);
  noStroke();
  fill(WHITE);
  text(scribbleClosedLoop ? "LOOP" : "2-WAY", gx + btnW * 1.5 + 4, btnY + btnH * 0.5);

  if (showTrajectory) {
    fill(188, 122, 38);
    stroke(255, 224, 145);
  } else {
    fill(48, 58, 73);
    stroke(110, 125, 140);
  }
  strokeWeight(1);
  rect(gx + (btnW + 4) * 2, btnY, btnW, btnH, 4);
  noStroke();
  fill(WHITE);
  text(showTrajectory ? "TRAJ:ON" : "TRAJ:OFF", gx + btnW * 2.5 + 8, btnY + btnH * 0.5);
}

// ============================================================
// HUD & SIDE-BY-SIDE INTERACTIVE CONTROLS
// ============================================================

float panelW() {
  return min(324, width * 0.48);
}

float panelH() {
  return min(556, height - 16);
}

float hudScaleY() {
  return min(1.0, (height - 16) / 556.0);
}

void drawMiniHudToggle() {
  fill(12, 22, 36, 220);
  stroke(GOLD);
  strokeWeight(1.3);
  rect(12, 12, 64, 26, 8);

  noStroke();
  fill(255, 221, 157);
  textAlign(CENTER, CENTER);
  textSize(10);
  text("HUD", 44, 25);
}

void drawHUD() {
  float x = 12;
  float y = 12;
  float w = panelW();
  float h = panelH();
  float sy = hudScaleY();

  noStroke();
  fill(12, 22, 36, 234);
  rect(x, y, w, h, 12);

  stroke(GOLD);
  strokeWeight(1.5);
  noFill();
  rect(x, y, w, h, 12);
  noStroke();

  fill(255, 221, 157);
  textAlign(LEFT, TOP);
  textSize(11.5);
  text("TAMIL HOUSE & VIMANA 3D", x + 12, y + 8 * sy);

  fill(175, 228, 245);
  textSize(8.2);
  text("3D PARAMETRIC HELIX / KNOTS & FAI BALLOON PATHS", x + 12, y + 23 * sy);

  fill(35, 50, 68);
  stroke(130, 155, 175);
  strokeWeight(1);
  rect(x + w - 48, y + 8 * sy, 36, 17 * sy, 5);
  noStroke();
  fill(WHITE);
  textAlign(CENTER, CENTER);
  textSize(8.5);
  text("HIDE", x + w - 30, y + 16.5 * sy);

  float sw = (w - 34) / 2.0;
  float col1X = x + 12;
  float col2X = x + 22 + sw;

  // Row 0: Brightness & Density
  drawSlider("BRIGHTNESS",   lampBrightness,    0.0,   1.2,  col1X, y + 38 * sy,  sw);
  drawSlider("DENSITY",      lampDensity,       0.1,   1.0,  col2X, y + 38 * sy,  sw);

  // Row 1: Flame Speed & Airflow
  drawSlider("FLAME SPD",    flameSpeed,        0.0,   0.4,  col1X, y + 72 * sy,  sw);
  drawSlider("AIRFLOW",      airflowSpeed,      0.0,   2.0,  col2X, y + 72 * sy,  sw);

  // Row 2: House Architectural Dimensions
  float sideDepthLen = 79.0 - towerRearZ;
  float frontWallLen = -65.0 - leftWallStartX;
  drawSlider("SIDE DEPTH",   sideDepthLen,    219.0, 339.0,  col1X, y + 106 * sy, sw);
  drawSlider("FRONT WALL",   frontWallLen,    275.0, 475.0,  col2X, y + 106 * sy, sw);

  // Row 3: Drones & Drone Speed
  drawCountSlider("DRONES",  droneCount,        0,     27,   col1X, y + 140 * sy, sw);
  drawSlider("DRONE SPD",    droneSpeed,        0.0,  24.0,  col2X, y + 140 * sy, sw);

  // Row 4: Vimana Altitude & Petal Angle
  drawSlider("VIMANA ALT",   vimanaAltitude,  530.0, 760.0,  col1X, y + 174 * sy, sw);
  drawSlider("PETAL ANGLE",  petalLowerAngle,   0.0,  0.82,  col2X, y + 174 * sy, sw);

  // Row 5: Petal Spread & Drone Orbit
  drawSlider("PETAL SPREAD", petalSpread,      0.80,  1.60,  col1X, y + 208 * sy, sw);
  drawSlider("DRONE ORBIT",  droneOrbitRadius, 18.0,  34.0,  col2X, y + 208 * sy, sw);

  // Row 6: Helix / 3D Curve Width & Length
  drawValueSlider("CURVE WIDTH",  curveWidth,   80.0, 340.0, col1X, y + 242 * sy, sw);
  drawValueSlider("CURVE LENGTH", curveLength,  80.0, 300.0, col2X, y + 242 * sy, sw);

  // Row 7: Helix / 3D Curve Height + Touch Button to Switch 3D Parametric Curves
  drawValueSlider("CURVE HEIGHT", curveHeight,   0.0, 180.0, col1X, y + 276 * sy, sw);

  float curveBtnY = y + 278 * sy;
  float curveBtnH = 23 * sy;
  fill(28, 128, 146);
  stroke(145, 245, 255);
  strokeWeight(1.2);
  rect(col2X, curveBtnY, sw, curveBtnH, 6);
  noStroke();
  fill(WHITE);
  textAlign(CENTER, CENTER);
  textSize(8.2);
  text(CURVE_NAMES[activeCurveType], col2X + sw * 0.5, curveBtnY + curveBtnH * 0.5);

  // Lamp Zones
  fill(255, 220, 150);
  textAlign(LEFT, TOP);
  textSize(8.8);
  text("LAMP ZONES", x + 12, y + 312 * sy);

  float bw = (w - 30) / 2.0;
  float bh = 21 * sy;

  for (int i = 0; i < 4; i++) {
    float bx = x + 12 + (i % 2) * (bw + 6);
    float by = y + (325 + (i / 2) * 25) * sy;

    if (zones[i]) {
      fill(204, 139, 57);
      stroke(255, 220, 150);
    } else {
      fill(48, 58, 73);
      stroke(100, 115, 130);
    }
    strokeWeight(1.2);
    rect(bx, by, bw, bh, 6);

    noStroke();
    fill(WHITE);
    textAlign(CENTER, CENTER);
    textSize(9.2);
    text(zoneNames[i], bx + bw * 0.5, by + bh * 0.5);
  }

  float rbh = 23 * sy;
  float row1Y = y + 380 * sy;

  if (showAirflow) {
    fill(32, 135, 155);
    stroke(135, 240, 255);
  } else {
    fill(42, 62, 78);
    stroke(120, 145, 165);
  }
  rect(x + 12, row1Y, bw, rbh, 6);
  noStroke();
  fill(WHITE);
  textAlign(CENTER, CENTER);
  textSize(9.2);
  text(showAirflow ? "AIRFLOW: ON" : "AIRFLOW: OFF", x + 12 + bw * 0.5, row1Y + rbh * 0.5);

  fill(42, 70, 87);
  stroke(155, 185, 200);
  rect(x + 18 + bw, row1Y, bw, rbh, 6);
  noStroke();
  fill(WHITE);
  text(nightMode ? "DAY VIEW" : "NIGHT VIEW", x + 18 + bw * 1.5, row1Y + rbh * 0.5);

  float row2Y = y + 408 * sy;

  if (backsideView) {
    fill(175, 110, 48);
    stroke(255, 220, 150);
  } else {
    fill(52, 74, 96);
    stroke(155, 185, 210);
  }
  rect(x + 12, row2Y, bw, rbh, 6);
  noStroke();
  fill(WHITE);
  text(backsideView ? "FRONT VIEW" : "BACKSIDE VIEW", x + 12 + bw * 0.5, row2Y + rbh * 0.5);

  if (vimanaView) {
    fill(185, 128, 42);
    stroke(255, 232, 160);
  } else {
    fill(52, 74, 96);
    stroke(155, 185, 210);
  }
  rect(x + 18 + bw, row2Y, bw, rbh, 6);
  noStroke();
  fill(WHITE);
  text(vimanaView ? "HOUSE VIEW" : "VIMANA VIEW", x + 18 + bw * 1.5, row2Y + rbh * 0.5);

  float row3Y = y + 436 * sy;

  fill(46, 76, 92);
  stroke(145, 180, 205);
  rect(x + 12, row3Y, bw, rbh, 6);
  noStroke();
  fill(WHITE);
  text(vimanaOrbitMode ? "VIMANA: FLIGHT" : "VIMANA: HOVER", x + 12 + bw * 0.5, row3Y + rbh * 0.5);

  fill(55, 70, 82);
  stroke(140, 165, 180);
  rect(x + 18 + bw, row3Y, bw, rbh, 6);
  noStroke();
  fill(WHITE);
  text("RESET CAMERA", x + 18 + bw * 1.5, row3Y + rbh * 0.5);

  float row4Y = y + 464 * sy;

  if (dronesAligned) {
    fill(28, 138, 148);
    stroke(145, 245, 255);
  } else {
    fill(188, 122, 38);
    stroke(255, 224, 145);
  }
  rect(x + 12, row4Y, bw, rbh, 6);
  noStroke();
  fill(WHITE);
  text(dronesAligned ? "3x3x3 CUBE: ON" : "ALIGN 3x3x3 CUBE", x + 12 + bw * 0.5, row4Y + rbh * 0.5);

  fill(46, 72, 92);
  stroke(145, 185, 210);
  rect(x + 18 + bw, row4Y, bw, rbh, 6);
  noStroke();
  fill(WHITE);
  text(droneLineMode ? "ALIGN: RANK LINE" : "ALIGN: 3x3x3 LED", x + 18 + bw * 1.5, row4Y + rbh * 0.5);

  fill(190, 205, 222);
  textAlign(LEFT, TOP);
  textSize(7.8);
  text("Drag outside panels to orbit | +/-: Zoom", x + 12, y + 495 * sy);
  text("Keys: K=3D Curve, T=Traj, A=Cube, P=Vimana", x + 12, y + 508 * sy);
}

void drawSlider(
  String label,
  float value,
  float minValue,
  float maxValue,
  float x, float y, float w
) {
  float n = constrain((value - minValue) / (maxValue - minValue), 0, 1);

  fill(235, 239, 245);
  textAlign(LEFT, TOP);
  textSize(8.2);
  text(label + " " + nf(n * 100, 0, 0) + "%", x, y);

  float ty = y + 16 * hudScaleY();

  stroke(80, 100, 120);
  strokeWeight(3.8);
  line(x, ty, x + w, ty);

  stroke(GOLD);
  line(x, ty, x + w * n, ty);

  noStroke();
  fill(255, 226, 151);
  ellipse(x + w * n, ty, 10.0, 10.0);
}

void drawValueSlider(
  String label,
  float value,
  float minValue,
  float maxValue,
  float x, float y, float w
) {
  float n = constrain((value - minValue) / (maxValue - minValue), 0, 1);

  fill(150, 245, 255);
  textAlign(LEFT, TOP);
  textSize(8.2);
  text(label + ": " + round(value), x, y);

  float ty = y + 16 * hudScaleY();

  stroke(80, 100, 120);
  strokeWeight(3.8);
  line(x, ty, x + w, ty);

  stroke(120, 240, 255);
  line(x, ty, x + w * n, ty);

  noStroke();
  fill(255, 232, 165);
  ellipse(x + w * n, ty, 10.0, 10.0);
}

void drawCountSlider(
  String label,
  int count,
  int minCount,
  int maxCount,
  float x, float y, float w
) {
  float n = constrain((count - minCount) / (float)(maxCount - minCount), 0, 1);

  fill(255, 226, 151);
  textAlign(LEFT, TOP);
  textSize(8.2);
  text(label + ": " + count + "/" + maxCount, x, y);

  float ty = y + 16 * hudScaleY();

  stroke(80, 100, 120);
  strokeWeight(3.8);
  line(x, ty, x + w, ty);

  stroke(GOLD);
  line(x, ty, x + w * n, ty);

  noStroke();
  fill(255, 226, 151);
  ellipse(x + w * n, ty, 10.0, 10.0);
}

// ============================================================
// TOUCH AND MOUSE CONTROLS
// ============================================================

void mousePressed() {
  previousMouseX = mouseX;
  previousMouseY = mouseY;
  selectedSlider = -1;

  // 1. Check Small Flight-Plane Scribble Pad (Bottom-Right)
  float px = scribblePadX();
  float py = scribblePadY();
  float pw = scribblePadW();
  float ph = scribblePadH();

  if (mouseX >= px && mouseX <= px + pw && mouseY >= py && mouseY <= py + ph) {
    if (mouseX >= px + pw - 28 && mouseX <= px + pw - 10 &&
        mouseY >= py + 6 && mouseY <= py + 22) {
      showScribblePad = !showScribblePad;
      return;
    }

    if (showScribblePad) {
      float gx = scribblePlotX();
      float gy = scribblePlotY();
      float gw = scribblePlotW();
      float gh = scribblePlotH();
      float btnY = gy + gh + 5;
      float btnH = 18;
      float btnW = (gw - 8) / 3.0;

      if (mouseY >= btnY && mouseY <= btnY + btnH) {
        if (mouseX >= gx && mouseX <= gx + btnW) {
          resetToDefaultFlightPath();
          return;
        }
        if (mouseX >= gx + btnW + 4 && mouseX <= gx + btnW * 2 + 4) {
          scribbleClosedLoop = !scribbleClosedLoop;
          if (hasCustomScribble && rawScribblePoints.size() >= 2) {
            finalizeScribbledFlightPath();
          } else {
            rebuildActiveParametricCurve();
          }
          return;
        }
        if (mouseX >= gx + (btnW + 4) * 2 && mouseX <= gx + gw) {
          showTrajectory = !showTrajectory;
          return;
        }
      }

      if (mouseX >= gx && mouseX <= gx + gw && mouseY >= gy && mouseY <= gy + gh) {
        scribbleDrawing = true;
        vimanaOrbitMode = true;
        rawScribblePoints.clear();
        rawScribblePoints.add(new PVector(padToWorldX(mouseX), 0, padToWorldZ(mouseY)));
        return;
      }
    }
    return;
  }

  // 2. Check Main Left HUD
  if (!showHUD) {
    if (mouseX >= 12 && mouseX <= 76 && mouseY >= 12 && mouseY <= 38) {
      showHUD = true;
    }
    return;
  }

  float x = 12;
  float y = 12;
  float w = panelW();
  float h = panelH();
  float sy = hudScaleY();

  if (mouseX < x || mouseX > x + w || mouseY < y || mouseY > y + h) {
    return;
  }

  if (mouseX >= x + w - 48 && mouseX <= x + w - 12 &&
      mouseY >= y + 8 * sy && mouseY <= y + 26 * sy) {
    showHUD = false;
    return;
  }

  float sw = (w - 34) / 2.0;
  float col1X = x + 12;
  float col2X = x + 22 + sw;

  // Check 3D Curve Switch Button (Right side of Row 7)
  float curveBtnY = y + 278 * sy;
  float curveBtnH = 23 * sy;
  if (mouseX >= col2X && mouseX <= col2X + sw &&
      mouseY >= curveBtnY && mouseY <= curveBtnY + curveBtnH) {
    cycleParametricCurve();
    return;
  }

  // Check 8 Slider Rows (15 sliders total; slot 15 is the 3D Curve button)
  float[] rowTracks = {
    y + (38  + 16) * sy,
    y + (72  + 16) * sy,
    y + (106 + 16) * sy,
    y + (140 + 16) * sy,
    y + (174 + 16) * sy,
    y + (208 + 16) * sy,
    y + (242 + 16) * sy,
    y + (276 + 16) * sy
  };

  for (int row = 0; row < 8; row++) {
    if (abs(mouseY - rowTracks[row]) < 14 * sy) {
      if (mouseX >= col1X - 6 && mouseX <= col1X + sw + 6) {
        selectedSlider = row * 2;
        updateSlider(selectedSlider, col1X, sw);
        return;
      }
      if (row < 7 && mouseX >= col2X - 6 && mouseX <= col2X + sw + 6) {
        selectedSlider = row * 2 + 1;
        updateSlider(selectedSlider, col2X, sw);
        return;
      }
    }
  }

  float bw = (w - 30) / 2.0;
  float bh = 21 * sy;
  for (int i = 0; i < 4; i++) {
    float bx = x + 12 + (i % 2) * (bw + 6);
    float by = y + (325 + (i / 2) * 25) * sy;
    if (mouseX >= bx && mouseX <= bx + bw &&
        mouseY >= by && mouseY <= by + bh) {
      zones[i] = !zones[i];
      return;
    }
  }

  float rbh = 23 * sy;
  float row1Y = y + 380 * sy;
  if (mouseY >= row1Y && mouseY <= row1Y + rbh) {
    if (mouseX >= x + 12 && mouseX <= x + 12 + bw) {
      showAirflow = !showAirflow;
      return;
    }
    if (mouseX >= x + 18 + bw && mouseX <= x + 18 + bw * 2) {
      nightMode = !nightMode;
      return;
    }
  }

  float row2Y = y + 408 * sy;
  if (mouseY >= row2Y && mouseY <= row2Y + rbh) {
    if (mouseX >= x + 12 && mouseX <= x + 12 + bw) {
      toggleBacksideView();
      return;
    }
    if (mouseX >= x + 18 + bw && mouseX <= x + 18 + bw * 2) {
      toggleVimanaView();
      return;
    }
  }

  float row3Y = y + 436 * sy;
  if (mouseY >= row3Y && mouseY <= row3Y + rbh) {
    if (mouseX >= x + 12 && mouseX <= x + 12 + bw) {
      vimanaOrbitMode = !vimanaOrbitMode;
      return;
    }
    if (mouseX >= x + 18 + bw && mouseX <= x + 18 + bw * 2) {
      resetCamera();
      return;
    }
  }

  float row4Y = y + 464 * sy;
  if (mouseY >= row4Y && mouseY <= row4Y + rbh) {
    if (mouseX >= x + 12 && mouseX <= x + 12 + bw) {
      toggleAlignDrones();
      return;
    }
    if (mouseX >= x + 18 + bw && mouseX <= x + 18 + bw * 2) {
      toggleAlignMode();
      return;
    }
  }
}

void mouseDragged() {
  if (scribbleDrawing) {
    float wx = padToWorldX(mouseX);
    float wz = padToWorldZ(mouseY);
    if (rawScribblePoints.size() == 0) {
      rawScribblePoints.add(new PVector(wx, 0, wz));
    } else {
      PVector last = rawScribblePoints.get(rawScribblePoints.size() - 1);
      if (dist(wx, wz, last.x, last.z) >= 8.0) {
        rawScribblePoints.add(new PVector(wx, 0, wz));
      }
    }
    previousMouseX = mouseX;
    previousMouseY = mouseY;
    return;
  }

  if (selectedSlider != -1) {
    float w = panelW();
    float sw = (w - 34) / 2.0;
    float sx = (selectedSlider % 2 == 0) ? (12 + 12) : (12 + 22 + sw);
    updateSlider(selectedSlider, sx, sw);
  } else {
    boolean inLeftHUD = showHUD && mouseX <= panelW() + 20 && mouseY <= panelH() + 20;
    boolean inRightPad = mouseX >= scribblePadX() - 10 && mouseY >= scribblePadY() - 10;
    if (!inLeftHUD && !inRightPad) {
      targetYaw += (mouseX - previousMouseX) * 0.006;
      targetPitch = constrain(
        targetPitch + (mouseY - previousMouseY) * 0.004,
        -0.25,
        0.55
      );
      cameraYaw = targetYaw;
      cameraPitch = targetPitch;
    }
  }

  previousMouseX = mouseX;
  previousMouseY = mouseY;
}

void mouseReleased() {
  if (scribbleDrawing) {
    scribbleDrawing = false;
    finalizeScribbledFlightPath();
  }
  selectedSlider = -1;
}

void updateSlider(int id, float x, float w) {
  float n = constrain((mouseX - x) / w, 0, 1);
  if (id == 0) lampBrightness   = lerp(0.0, 1.2, n);
  if (id == 1) lampDensity      = lerp(0.1, 1.0, n);
  if (id == 2) flameSpeed       = lerp(0.0, 0.4, n);
  if (id == 3) airflowSpeed     = lerp(0.0, 2.0, n);
  if (id == 4) {
    towerRearZ = lerp(-140.0, -260.0, n);
    rebuildGardenAndPalms();
  }
  if (id == 5) {
    leftWallStartX = lerp(-340.0, -540.0, n);
    rebuildGardenAndPalms();
    createLamps();
  }
  if (id == 6) droneCount       = round(lerp(0, 27, n));
  if (id == 7) droneSpeed       = lerp(0.0, 24.0, n);
  if (id == 8) vimanaAltitude   = lerp(530.0, 760.0, n);
  if (id == 9) {
    petalLowerAngle = lerp(0.0, 0.82, n);
    rebuildVimanaPetals();
  }
  if (id == 10) {
    petalSpread = lerp(0.80, 1.60, n);
    rebuildVimanaPetals();
  }
  if (id == 11) droneOrbitRadius = lerp(18.0, 34.0, n);
  if (id == 12) {
    curveWidth = lerp(80.0, 340.0, n);
    rebuildActiveParametricCurve();
  }
  if (id == 13) {
    curveLength = lerp(80.0, 300.0, n);
    rebuildActiveParametricCurve();
  }
  if (id == 14) {
    curveHeight = lerp(0.0, 180.0, n);
    rebuildActiveParametricCurve();
  }
}

void toggleAlignDrones() {
  dronesAligned = !dronesAligned;
  if (dronesAligned && !droneLineMode && droneCount < 27) {
    droneCount = 27;
  } else if (dronesAligned && droneCount == 0) {
    droneCount = 9;
  }
}

void toggleAlignMode() {
  droneLineMode = !droneLineMode;
  if (dronesAligned && !droneLineMode && droneCount < 27) {
    droneCount = 27;
  }
}

void toggleBacksideView() {
  backsideView = !backsideView;
  vimanaView = false;
  targetPanY = 0.0;
  if (backsideView) {
    targetYaw   = PI - 0.12;
    targetPitch = 0.14;
    targetZoom  = 0.90;
  } else {
    targetYaw   = -0.08;
    targetPitch = 0.10;
    targetZoom  = 0.90;
  }
}

void toggleVimanaView() {
  vimanaView = !vimanaView;
  backsideView = false;
  if (vimanaView) {
    targetPitch = 0.16;
    targetZoom  = 1.15;
  } else {
    targetYaw   = -0.08;
    targetPitch = 0.10;
    targetZoom  = 0.90;
    targetPanY  = 0.0;
  }
}

void resetCamera() {
  backsideView     = false;
  vimanaView       = false;
  vimanaOrbitMode  = true;
  dronesAligned    = false;
  droneLineMode    = false;
  droneAlignBlend  = 0.0;
  towerRearZ       = -185.0;
  leftWallStartX   = -480.0;
  droneCount       = 6;
  droneSpeed       = 14.0;
  droneOrbitRadius = 23.0;
  petalLowerAngle  = 0.22;
  petalSpread      = 1.12;
  activeCurveType  = 0;
  curveWidth       = 225.0;
  curveLength      = 165.0;
  curveHeight      = 110.0;
  rebuildGardenAndPalms();
  rebuildVimanaPetals();
  createLamps();
  resetToDefaultFlightPath();
  targetYaw   = -0.08;
  targetPitch = 0.10;
  targetZoom  = 0.90;
  targetPanY  = 0.0;
}

// ============================================================
// MOUSE WHEEL COMPATIBILITY FIX FOR APDE
// ============================================================

void mouseWheel(processing.event.MouseEvent event) {
  // Intentionally empty for APDE compatibility.
}

// ============================================================
// KEYBOARD CONTROLS
// ============================================================

void keyPressed() {
  if (key == 'h' || key == 'H') showHUD = !showHUD;
  if (key == 'r' || key == 'R') resetCamera();
  if (key == 'n' || key == 'N') nightMode = !nightMode;
  if (key == 'v' || key == 'V') showAirflow = !showAirflow;
  if (key == 'b' || key == 'B') toggleBacksideView();
  if (key == 'p' || key == 'P') toggleVimanaView();
  if (key == 'm' || key == 'M') vimanaOrbitMode = !vimanaOrbitMode;
  if (key == 'a' || key == 'A') toggleAlignDrones();
  if (key == 'g' || key == 'G') toggleAlignMode();
  if (key == 't' || key == 'T') showTrajectory = !showTrajectory;
  if (key == 'c' || key == 'C') resetToDefaultFlightPath();
  if (key == 'k' || key == 'K') cycleParametricCurve();
  if (key == '+' || key == '=') targetZoom = min(2.00, targetZoom + 0.1);
  if (key == '-')                targetZoom = max(0.55, targetZoom - 0.1);
}
