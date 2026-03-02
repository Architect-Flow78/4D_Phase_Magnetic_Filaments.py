# 4D_Phase_Magnetic_Filaments.py
# ==============================================================================
# 4D PHASE TOPOLOGY: THE ORIGIN OF MAGNETIC FILAMENTS
# 
# Standard Physics: 
# Observes twisted magnetic/radio filaments in 3D space and assumes 
# complex "forces" or dynamos are bending matter.
#
# Toroidal Phase Topology:
# Maps the system into 4D Phase Space (Clifford Torus). In 4D, there are 
# NO forces. The "twisted filaments" are simply straight lines (geodesics) 
# moving along the constant phase gradient Δθ = 0. When this 4D geometry 
# is stereographically projected into our 3D perception, the straight 
# phase-lines emerge as twisted 3D spirals. 
# ==============================================================================

import numpy as np
import matplotlib.pyplot as plt
import matplotlib.animation as animation
from mpl_toolkits.mplot3d import Axes3D

# ============================================================
# 1. 4D PHASE SPACE DEFINITION (CLIFFORD TORUS)
# ============================================================
# A Clifford torus lives in R4 and is defined by two independent phases: θ1 and θ2
# (x, y, z, w) = (cos(θ1), sin(θ1), cos(θ2), sin(θ2))

def clifford_torus_geodesics(num_lines=12, points_per_line=500):
    lines_4d = []
    t = np.linspace(0, 4 * np.pi, points_per_line)
    
    # We define straight paths in phase space (θ1 = a*t, θ2 = b*t)
    # The ratio a/b determines the winding. 
    # This winding is the true nature of the "magnetic filaments"
    for i in range(num_lines):
        phase_offset = (2 * np.pi / num_lines) * i
        theta1 = 1.0 * t + phase_offset
        theta2 = 1.618 * t  # Golden ratio winding for maximum sovereign coherence
        
        # 4D Coordinates
        x = np.cos(theta1)
        y = np.sin(theta1)
        z = np.cos(theta2)
        w = np.sin(theta2)
        
        lines_4d.append(np.vstack((x, y, z, w)))
    return lines_4d

# ============================================================
# 2. STEREOGRAPHIC PROJECTION (4D -> 3D Perception)
# ============================================================
# Projects a point from the 4-sphere down to 3D space.
# This represents how our physical universe "sees" the higher phase topology.

def project_4d_to_3d(lines_4d):
    lines_3d = []
    for line in lines_4d:
        x, y, z, w = line
        # Stereographic projection formula from the pole w = 1
        denominator = 1.0 - w + 1e-5 
        
        X_3d = x / denominator
        Y_3d = y / denominator
        Z_3d = z / denominator
        
        lines_3d.append(np.vstack((X_3d, Y_3d, Z_3d)))
    return lines_3d

# ============================================================
# 3. VISUALIZATION ENGINE
# ============================================================
lines_4d = clifford_torus_geodesics(num_lines=16)
lines_3d = project_4d_to_3d(lines_4d)

fig = plt.figure(figsize=(10, 10), facecolor='#0a0a1a')
ax = fig.add_subplot(111, projection='3d')
fig.subplots_adjust(left=0, right=1, bottom=0, top=0.95)
ax.set_facecolor('#0a0a1a')
ax.axis('off')

# Limits for the 3D projection
LIMIT = 4
ax.set_xlim(-LIMIT, LIMIT)
ax.set_ylim(-LIMIT, LIMIT)
ax.set_zlim(-LIMIT, LIMIT)

header_text = ("4D PHASE SPACE PROJECTION\n"
               "What appear as twisted forces (magnetic filaments) in 3D\n"
               "are perfectly straight lines (geodesics) in 4D Topology.")
ax.set_title(header_text, color='cyan', fontsize=12, fontweight='bold', pad=20)

# Initialize line objects
plot_lines = []
for _ in range(len(lines_3d)):
    line, = ax.plot([], [], [], color='cyan', alpha=0.6, linewidth=1.5)
    plot_lines.append(line)

# Add a glowing core (Phase Center)
ax.scatter([0], [0], [0], color='white', s=100, alpha=0.5)

FRAMES = 180

def update(frame):
    # Reveal the paths dynamically to show "flow"
    reveal_idx = int((frame / FRAMES) * 500)
    
    for i, line_data in enumerate(lines_3d):
        X, Y, Z = line_data
        
        # Color shift for visual depth (Cyan to Magenta based on index)
        r = i / len(lines_3d)
        color = (r, 1-r, 1.0)
        
        plot_lines[i].set_data(X[:reveal_idx], Y[:reveal_idx])
        plot_lines[i].set_3d_properties(Z[:reveal_idx])
        plot_lines[i].set_color(color)
    
    # Cinematic camera rotation
    ax.view_init(elev=30 + 15 * np.sin(frame * 0.05), azim=frame * 1.5)
    return plot_lines

print("Projecting 4D Clifford Torus into 3D Space...")
ani = animation.FuncAnimation(fig, update, frames=FRAMES, interval=40, blit=False)

output_filename = '4D_phase_filaments.gif'
ani.save(output_filename, writer='pillow', fps=25, dpi=120, savefig_kwargs={'facecolor': '#0a0a1a'})
print(f"Render complete. Saved as: {output_filename}")
