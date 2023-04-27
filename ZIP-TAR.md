import java.io.File;
import java.io.FileInputStream;
import java.io.IOException;
import java.io.InputStream;

public class ArchiveValidator {

    private static final byte[] ZIP_SIGNATURE = { 0x50, 0x4B, 0x03, 0x04 };
    private static final String TAR_SIGNATURE = "ustar";

    public static boolean isZipArchive(File file) throws IOException {
        try (InputStream input = new FileInputStream(file)) {
            byte[] signature = new byte[4];
            int bytesRead = input.read(signature);
            return bytesRead == 4 && isSignatureMatch(signature, ZIP_SIGNATURE);
        }
    }

    public static boolean isTarArchive(File file) throws IOException {
        try (InputStream input = new FileInputStream(file)) {
            byte[] signature = new byte[257];
            int bytesRead = input.read(signature);
            return bytesRead >= 257 && isSignatureMatch(signature, TAR_SIGNATURE.getBytes());
        }
    }

    private static boolean isSignatureMatch(byte[] data, byte[] signature) {
        if (data == null || signature == null || data.length < signature.length) {
            return false;
        }
        for (int i = 0; i < signature.length; i++) {
            if (data[i] != signature[i]) {
                return false;
            }
        }
        return true;
    }
}
