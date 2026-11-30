import SwiftUI
import Network
import NetworkExtension
import UniformTypeIdentifiers

@main
struct MCInstallerApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}

struct ContentView: View {
    @State private var statusMessage = "Tap 'Start My VPN' first, then pick your Minecraft .ipa."
    @State private var vpnActive = false
    @State private var selectedIPAName: String?
    @State private var localIPAPath: URL?
    @State private var pickingIPA = false
    
    var body: some View {
        NavigationStack {
            VStack(spacing: 18) {
                VStack(spacing: 8) {
                    Image(systemName: vpnActive ? "checkmark.shield.fill" : "shield.slash.fill")
                        .font(.system(size: 46))
                        .foregroundStyle(vpnActive ? .green : .orange)
                    
                    Text(vpnActive ? "My Custom VPN: ON" : "My Custom VPN: OFF")
                        .font(.headline)
                    
                    Text(statusMessage)
                        .font(.subheadline)
                        .foregroundStyle(.secondary)
                        .multilineTextAlignment(.center)
                        .padding(.horizontal)
                }
                .padding()
                .frame(maxWidth: .infinity)
                .background(Color(.secondarySystemBackground))
                .cornerRadius(16)
                
                Button {
                    startMyCustomVPN()
                } label: {
                    Label("1. Start My Custom VPN", systemImage: "power")
                        .frame(maxWidth: .infinity)
                }
                .buttonStyle(.borderedProminent)
                
                Button {
                    pickingIPA = true
                } label: {
                    Label(
                        selectedIPAName == nil ? "2. Select Minecraft (.ipa)" : "Selected: \(selectedIPAName!)",
                        systemImage: "cube.box.fill"
                    )
                    .frame(maxWidth: .infinity)
                }
                .buttonStyle(.bordered)
                
                Spacer()
                
                Button {
                    connectToLockdownd()
                } label: {
                    Label("3. Connect Daemon via My VPN", systemImage: "bolt.fill")
                        .font(.headline)
                        .frame(maxWidth: .infinity)
                        .padding(.vertical, 6)
                }
                .buttonStyle(.borderedProminent)
                .tint(.green)
                .disabled(localIPAPath == nil)
            }
            .padding()
            .navigationTitle("MC VPN Installer")
            .fileImporter(isPresented: $pickingIPA, allowedContentTypes: [.data, .archive, .item]) { result in
                if case .success(let url) = result {
                    let access = url.startAccessingSecurityScopedResource()
                    defer { if access { url.stopAccessingSecurityScopedResource() } }
                    let dest = FileManager.default.temporaryDirectory.appendingPathComponent(url.lastPathComponent)
                    try? FileManager.default.removeItem(at: dest)
                    try? FileManager.default.copyItem(at: url, to: dest)
                    localIPAPath = dest
                    selectedIPAName = url.lastPathComponent
                    statusMessage = "Loaded \(url.lastPathComponent)"
                }
            }
        }
    }
    
    func startMyCustomVPN() {
        NETunnelProviderManager.loadAllFromPreferences { managers, error in
            let manager = managers?.first ?? NETunnelProviderManager()
            let proto = NETunnelProviderProtocol()
            proto.providerBundleIdentifier = "com.mcinstaller.app.tunnel"
            proto.serverAddress = "10.7.0.1"
            
            manager.protocolConfiguration = proto
            manager.localizedDescription = "MC Loopback VPN"
            manager.isEnabled = true
            
            manager.saveToPreferences { saveError in
                if let saveError = saveError {
                    DispatchQueue.main.async {
                        self.statusMessage = "VPN Config Error (Check Entitlements): \(saveError.localizedDescription)"
                    }
                    return
                }
                manager.loadFromPreferences { _ in
                    do {
                        try manager.connection.startVPNTunnel()
                        DispatchQueue.main.async {
                            self.vpnActive = true
                            self.statusMessage = "Custom VPN Tunnel Started!"
                        }
                    } catch {
                        DispatchQueue.main.async {
                            self.statusMessage = "Tunnel Start Error: \(error.localizedDescription)"
                        }
                    }
                }
            }
        }
    }
    
    func connectToLockdownd() {
        statusMessage = "Connecting to 10.7.0.1:62078..."
        let connection = NWConnection(host: "10.7.0.1", port: 62078, using: .tcp)
        connection.stateUpdateHandler = { state in
            DispatchQueue.main.async {
                switch state {
                case .ready:
                    self.statusMessage = "Connected to iPad lockdownd daemon over your VPN!"
                case .failed(let error):
                    self.statusMessage = "Connection failed: \(error.localizedDescription)"
                default:
                    break
                }
            }
        }
        connection.start(queue: .global())
    }
}
